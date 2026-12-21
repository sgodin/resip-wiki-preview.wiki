## Out-of-dialog requests

Requests such as OPTIONS that are not part of a call or subscription. Install an `OutOfDialogHandler` for each method you send or receive:

```cpp
dum.addOutOfDialogHandler(resip::OPTIONS, &handler);
```

Send one:

```cpp
dum.send(dum.makeOutOfDialogRequest(target, resip::OPTIONS));
```

`onSuccess` or `onFailure` reports the result. Incoming requests arrive in `onReceivedRequest`:

```cpp
void onReceivedRequest(resip::ServerOutOfDialogReqHandle req,
                       const resip::SipMessage& request) override
{
   req->send(req->answerOptions());   // or req->accept() / req->reject(code)
}
```

`answerOptions` builds a response listing your capabilities. To include SDP:

```cpp
auto response = req->answerOptions();
response->setContents(&sdp);
req->send(response);
```

An OPTIONS received inside a call does not reach this handler: DUM answers it with 200 itself, as peers use it to check that the session is alive. One received in a dialog without a call, such as a subscription, does reach it.

To attach your own object, or pick a [profile](DUM-Profiles) for these requests, use the [`AppDialogSet` factory](DUM-Per-Call-State) as for calls.

## Paging (MESSAGE)

```cpp
master->addSupportedMethod(resip::MESSAGE);
master->addSupportedMimeType(resip::MESSAGE, resip::Mime("text", "plain"));
dum.setClientPagerMessageHandler(&handler);
dum.setServerPagerMessageHandler(&handler);
```

Unlike the other `make` methods, `makePagerMessage` returns a handle. Give it the body with `page`:

```cpp
resip::ClientPagerMessageHandle pager = dum.makePagerMessage(target);
pager->page(std::make_unique<resip::PlainContents>("Hello"));
```

`ClientPagerMessageHandler` reports `onSuccess` or `onFailure`, the latter returning the body that was not delivered. Incoming messages reach `ServerPagerMessageHandler::onMessageArrived`; answer with `accept` or `reject` on the handle, then `send`.

MESSAGE inside a call is different: see [Invite sessions](DUM-Invite-Sessions#requests-inside-a-call).

---
_Checked against the reSIProcate master branch, December 2026._
