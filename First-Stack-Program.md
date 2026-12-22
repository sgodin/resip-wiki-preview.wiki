# Your first stack program

A complete program on the stack alone, without DUM. It listens on UDP and TCP, answers `MESSAGE` and `OPTIONS`, and sends a `MESSAGE` if you give it a target. Read [Stack architecture](Stack-Architecture) for the ideas, and [Building](DeveloperQuickstart) to get the libraries.

```cpp
#include <cstdlib>
#include <iostream>
#include <memory>

#include "resip/stack/EventStackThread.hxx"
#include "resip/stack/Helper.hxx"
#include "resip/stack/PlainContents.hxx"
#include "resip/stack/SipMessage.hxx"
#include "resip/stack/SipStack.hxx"
#include "resip/stack/TransactionUser.hxx"
#include "resip/stack/TransactionUserMessage.hxx"
#include "rutil/Log.hxx"

using namespace resip;

class MessagingUser : public TransactionUser
{
   public:
      explicit MessagingUser(SipStack& stack) : mStack(stack) {}

      const Data& name() const override
      {
         static const Data name("MessagingUser");
         return name;
      }

      void sendText(const NameAddr& target, const NameAddr& from, const Data& text)
      {
         std::unique_ptr<SipMessage> request(Helper::makeRequest(target, from, MESSAGE));
         PlainContents body(text);
         request->setContents(&body);
         mStack.send(std::move(request), this);
      }

      // Handle one message from the stack, waiting up to ms for it.
      // Returns false once the stack has removed this TransactionUser.
      bool process(int ms)
      {
         std::unique_ptr<Message> message(mFifo.getNext(ms));
         if (!message)
         {
            return true;
         }

         if (auto* tu = dynamic_cast<TransactionUserMessage*>(message.get()))
         {
            return tu->type() != TransactionUserMessage::TransactionUserRemoved;
         }

         if (auto* sip = dynamic_cast<SipMessage*>(message.get()))
         {
            if (sip->isRequest())
            {
               onRequest(*sip);
            }
            else
            {
               std::cout << "Response: " << sip->header(h_StatusLine).statusCode() << " "
                         << sip->header(h_StatusLine).reason() << std::endl;
            }
         }
         return true;
      }

   private:
      void onRequest(const SipMessage& request)
      {
         int code = 405;
         switch (request.method())
         {
            case ACK:
               return;   // never answered
            case MESSAGE:
               if (auto* text = dynamic_cast<PlainContents*>(request.getContents()))
               {
                  std::cout << request.header(h_From).uri() << " says: " << text->text() << std::endl;
                  code = 200;
               }
               else
               {
                  code = 415;
               }
               break;
            case OPTIONS:
               code = 200;
               break;
            default:
               break;
         }
         SipMessage response;
         Helper::makeResponse(response, request, code);
         mStack.send(response, this);
      }

      SipStack& mStack;
};

// usage: first_stack <port> [target-uri]
int main(int argc, char* argv[])
{
   if (argc < 2)
   {
      std::cerr << "usage: " << argv[0] << " <port> [target-uri]" << std::endl;
      return 1;
   }
   Log::initialize(Log::Cout, Log::Warning, argv[0]);
   const int port = std::atoi(argv[1]);

   EventStackSimpleMgr eventMgr("event");
   SipStackOptions options;
   eventMgr.setOptions(options);
   SipStack stack(options);
   stack.addTransport(UDP, port);
   stack.addTransport(TCP, port);

   MessagingUser user(stack);
   stack.registerTransactionUser(user);

   eventMgr.getThread().addStack(stack);
   eventMgr.getThread().run();

   if (argc > 2)
   {
      NameAddr from;
      from.uri().user() = "me";
      from.uri().host() = "127.0.0.1";
      from.uri().port() = port;
      user.sendText(NameAddr(Data(argv[2])), from, "Hello");
   }

   // Run for half a minute, then leave.
   for (int i = 0; i < 300; ++i)
   {
      user.process(100);
   }

   stack.unregisterTransactionUser(user);
   while (user.process(100))
   {
   }

   eventMgr.getThread().shutdown();
   eventMgr.getThread().join();
   return 0;
}
```

Run it twice:

```
first_stack 5070
first_stack 5071 sip:you@127.0.0.1:5070
```

The first prints the text and the second prints `Response: 200 OK`. Each leaves after half a minute. You may see a warning at exit that server transactions remain: a transaction stays for a while after its response to absorb retransmissions.

## What the parts do

* **`TransactionUser`.** The stack puts everything for you on `mFifo`: SIP messages and a few control messages. `name` is used in logs.
* **Which requests you get.** By default, requests with a `sip:` or `sips:` request URI. To narrow this, give the constructor a `MessageFilterRuleList` (by scheme, host, method and event package) or override `isForMe`. With several TUs, each new request goes to the first that accepts it, in registration order.
* **Sending.** `send(msg, this)` names the TU that gets the responses. Always pass it.
* **Responding.** Every request except `ACK` needs a final response. `Helper::makeResponse` copies what a response must carry.
* **Building requests.** `Helper` has `makeRequest`, `makeInvite`, `makeRegister`, `makeMessage`, `makeSubscribe`, `makePublish` and `makeCancel`. The `Contact` it creates has no host; the stack fills it in.
* **Event loop.** `EventStackSimpleMgr` creates the poll group and the thread that runs the stack. Call `setOptions` before constructing the stack. See [Threading and event loop](Threading-and-Event-Loop).
* **Leaving.** `unregisterTransactionUser` is asynchronous. Keep reading until `TransactionUserRemoved` arrives, then stop the stack's thread and destroy your objects.

## Next

* [SIP messages and bodies](SIP-Messages-and-Bodies) to read and change what you receive
* [`resip/stack/test`](https://github.com/resiprocate/resiprocate/tree/master/resip/stack/test) has more programs, including `testStack`, a load test
