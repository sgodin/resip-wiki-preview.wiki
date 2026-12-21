This tutorial builds a small SIP user agent with the [Dialog Usage Manager](DUM-Overview) (DUM). It registers with a server, places or answers one call, hangs up and shuts down cleanly.

No audio is sent. The program offers a fixed SDP body so that signalling completes; a real application gets its SDP from a media engine such as the one used by recon.

For a fuller application, see [`basicClient`](https://github.com/resiprocate/resiprocate/blob/master/resip/dum/test/basicClient.cxx) and its [`BasicClientUserAgent`](https://github.com/resiprocate/resiprocate/blob/master/resip/dum/test/basicClientUserAgent.cxx). It is the best sample in the repository to copy from: many calls at once, subscriptions, outbound support, TLS and command line options.

## What the program does

1. Creates a `SipStack` with UDP and TCP transports, running in its own thread.
2. Creates a `DialogUsageManager` and a [profile](DUM-Profiles) holding the identity and password.
3. Installs [handlers](DUM-Overview#handlers), the objects DUM calls back.
4. Sends a REGISTER and, optionally, an INVITE.
5. Processes DUM events until the call ends.
6. [Shuts down](DUM-Application-Lifecycle#shutting-down).

## The code

```cpp
#include "resip/stack/SdpContents.hxx"
#include "resip/stack/SipStack.hxx"
#include "resip/dum/ClientAuthManager.hxx"
#include "resip/dum/ClientInviteSession.hxx"
#include "resip/dum/ClientRegistration.hxx"
#include "resip/dum/DialogUsageManager.hxx"
#include "resip/dum/DumShutdownHandler.hxx"
#include "resip/dum/InviteSessionHandler.hxx"
#include "resip/dum/MasterProfile.hxx"
#include "resip/dum/RegistrationHandler.hxx"
#include "resip/dum/ServerInviteSession.hxx"
#include "resip/dum/ServerSubscription.hxx"
#include "resip/stack/EventStackThread.hxx"
#include "rutil/FdPoll.hxx"
#include "rutil/Log.hxx"

#include <ctime>
#include <iostream>
#include <memory>
#include <string>

using namespace resip;

// A fixed SDP body so that offer/answer can complete.  No media is sent:
// a real application gets this from its media engine.
static const Data sdpText(
   "v=0\r\n"
   "o=- 1 1 IN IP4 127.0.0.1\r\n"
   "s=-\r\n"
   "c=IN IP4 127.0.0.1\r\n"
   "t=0 0\r\n"
   "m=audio 40000 RTP/AVP 0\r\n"
   "a=rtpmap:0 PCMU/8000\r\n");

class UserAgent : public ClientRegistrationHandler,
                  public InviteSessionHandler,
                  public DumShutdownHandler
{
   public:
      UserAgent() :
         mHfv(sdpText.data(), (unsigned int)sdpText.size()),
         mSdp(mHfv, Mime("application", "sdp"))
      {}

      const SdpContents& sdp() const { return mSdp; }

      ClientRegistrationHandle mRegistration;
      InviteSessionHandle mCall;
      time_t mConnectedAt = 0;
      bool mCallEnded = false;
      bool mShutdownComplete = false;

      // Registration
      void onSuccess(ClientRegistrationHandle h, const SipMessage&) override
      {
         mRegistration = h;
         std::cout << "Registered" << std::endl;
      }
      void onRemoved(ClientRegistrationHandle, const SipMessage&) override
      {
         std::cout << "Registration removed" << std::endl;
      }
      void onFailure(ClientRegistrationHandle, const SipMessage& msg) override
      {
         std::cout << "Registration failed: " << msg.brief() << std::endl;
      }
      int onRequestRetry(ClientRegistrationHandle, int, const SipMessage&) override
      {
         return -1;   // -1: give up.  0: retry now.  n: retry in n seconds
      }

      // Calls: setup
      void onNewSession(ClientInviteSessionHandle h, InviteSession::OfferAnswerType, const SipMessage&) override
      {
         mCall = h->getSessionHandle();
      }
      void onNewSession(ServerInviteSessionHandle h, InviteSession::OfferAnswerType, const SipMessage& msg) override
      {
         std::cout << "Incoming call from " << msg.header(h_From).uri() << std::endl;
         mCall = h->getSessionHandle();
         h->provisional(180);
      }
      void onOffer(InviteSessionHandle h, const SipMessage&, const SdpContents&) override
      {
         h->provideAnswer(mSdp);
         // A new incoming call also has to be accepted.  A re-INVITE does not.
         ServerInviteSession* incoming = dynamic_cast<ServerInviteSession*>(h.get());
         if (incoming && !incoming->isAccepted())
         {
            incoming->accept();
         }
      }
      void onOfferRequired(InviteSessionHandle h, const SipMessage&) override
      {
         // The INVITE or re-INVITE had no SDP, so we make the offer
         h->provideOffer(mSdp);
         ServerInviteSession* incoming = dynamic_cast<ServerInviteSession*>(h.get());
         if (incoming && !incoming->isAccepted())
         {
            incoming->accept();
         }
      }
      void onAnswer(InviteSessionHandle, const SipMessage&, const SdpContents&) override {}
      void onOfferRejected(InviteSessionHandle, const SipMessage*) override {}
      void onProvisional(ClientInviteSessionHandle, const SipMessage& msg) override
      {
         std::cout << "Progress: " << msg.brief() << std::endl;
      }
      void onEarlyMedia(ClientInviteSessionHandle, const SipMessage&, const SdpContents&) override {}
      void onConnected(ClientInviteSessionHandle, const SipMessage&) override
      {
         std::cout << "Call connected" << std::endl;
         mConnectedAt = time(nullptr);
      }
      void onConnected(InviteSessionHandle, const SipMessage&) override
      {
         std::cout << "Call connected" << std::endl;
      }

      // Calls: teardown
      void onFailure(ClientInviteSessionHandle, const SipMessage& msg) override
      {
         std::cout << "Call failed: " << msg.brief() << std::endl;
      }
      void onTerminated(InviteSessionHandle, InviteSessionHandler::TerminatedReason, const SipMessage*) override
      {
         std::cout << "Call ended" << std::endl;
         mCallEnded = true;
      }
      void onForkDestroyed(ClientInviteSessionHandle) override {}
      void onRedirected(ClientInviteSessionHandle, const SipMessage&) override {}

      // Requests inside a call.  Answer them even if the application ignores them.
      void onInfo(InviteSessionHandle h, const SipMessage&) override { h->acceptNIT(); }
      void onInfoSuccess(InviteSessionHandle, const SipMessage&) override {}
      void onInfoFailure(InviteSessionHandle, const SipMessage&) override {}
      void onMessage(InviteSessionHandle h, const SipMessage&) override { h->acceptNIT(); }
      void onMessageSuccess(InviteSessionHandle, const SipMessage&) override {}
      void onMessageFailure(InviteSessionHandle, const SipMessage&) override {}
      void onRefer(InviteSessionHandle, ServerSubscriptionHandle sub, const SipMessage&) override
      {
         sub->send(sub->reject(603));   // transfers are not supported here
      }
      void onReferNoSub(InviteSessionHandle h, const SipMessage&) override { h->rejectReferNoSub(603); }
      void onReferRejected(InviteSessionHandle, const SipMessage&) override {}
      void onReferAccepted(InviteSessionHandle, ClientSubscriptionHandle, const SipMessage&) override {}

      // Shutdown
      void onDumCanBeDeleted() override { mShutdownComplete = true; }

   private:
      HeaderFieldValue mHfv;
      SdpContents mSdp;
};

int main(int argc, char* argv[])
{
   if (argc < 3)
   {
      std::cerr << "usage: first_ua <local-port> <your-aor> [password] [uri-to-call]" << std::endl;
      return 1;
   }
   const int port = std::stoi(argv[1]);
   const NameAddr aor(argv[2]);
   const Data password(argc > 3 ? argv[3] : "");
   const bool caller = argc > 4;

   Log::initialize(Log::Cout, Log::Warning, argv[0]);

   // Declaration order matters: objects are destroyed in reverse order, so DUM
   // goes first, while the stack and the handler it uses still exist
   UserAgent ua;
   std::unique_ptr<FdPollGrp> pollGrp(FdPollGrp::create());
   EventThreadInterruptor interruptor(*pollGrp);
   SipStack stack(nullptr, DnsStub::EmptyNameserverList, &interruptor, false, nullptr, nullptr, pollGrp.get());
   EventStackThread stackThread(stack, interruptor, *pollGrp);
   stack.addTransport(UDP, port);
   stack.addTransport(TCP, port);
   DialogUsageManager dum(stack);

   auto profile = std::make_shared<MasterProfile>();
   profile->setDefaultFrom(aor);
   if (!password.empty())
   {
      // With a plain text password, DUM hashes it using the realm in the challenge
      profile->setDigestCredential(aor.uri().host(), aor.uri().user(), password);
   }
   dum.setMasterProfile(profile);
   dum.setClientAuthManager(std::make_unique<ClientAuthManager>());
   dum.setClientRegistrationHandler(&ua);
   dum.setInviteSessionHandler(&ua);

   // The stack runs in its own thread.  DUM, and every callback, runs in this one
   stack.run();
   stackThread.run();

   if (!password.empty())
   {
      dum.send(dum.makeRegistration(aor));
   }
   if (caller)
   {
      dum.send(dum.makeInviteSession(NameAddr(argv[4]), &ua.sdp()));
   }

   // A caller hangs up after 5 seconds; otherwise run for 60 seconds
   const time_t started = time(nullptr);
   bool hungUp = false;
   while (!ua.mCallEnded && time(nullptr) - started < 60)
   {
      dum.process(100);

      if (!hungUp && ua.mConnectedAt && time(nullptr) - ua.mConnectedAt >= 5 && ua.mCall.isValid())
      {
         ua.mCall->end();
         hungUp = true;
      }
   }

   // Shut down: end every usage, then keep processing until DUM says it is done
   if (ua.mCall.isValid())
   {
      ua.mCall->end();
   }
   if (ua.mRegistration.isValid())
   {
      ua.mRegistration->end();
   }
   dum.shutdown(&ua);
   while (!ua.mShutdownComplete)
   {
      dum.process(100);
   }

   stackThread.shutdown();
   stackThread.join();
   return 0;
}
```

## Building

Build reSIProcate first (see the [README](https://github.com/resiprocate/resiprocate/blob/master/README.md)), then compile the program against the `dum`, `resip` (`resiprocate` on Windows) and `rutil` libraries and the libraries they depend on, such as OpenSSL and ares. Use the same preprocessor definitions as your reSIProcate build.

## Running

Two copies on one machine can call each other without a server. In one terminal, wait for a call:

```
first_ua 5094 sip:bob@127.0.0.1:5094
```

In another, call it:

```
first_ua 5092 sip:alice@127.0.0.1:5092 "" sip:bob@127.0.0.1:5094
```

The caller prints `Progress: ... 180`, then `Call connected`, and hangs up after five seconds.

To register, give a password and use the registrar's domain in your address of record:

```
first_ua 5092 sip:alice@example.com secret
```

## Where to go next

* [Per-call state](DUM-Per-Call-State): the first change to make when you need more than one call
* [Invite sessions](DUM-Invite-Sessions)
* [Threading](DUM-Threading)

---
_Checked against the reSIProcate master branch, December 2026._
