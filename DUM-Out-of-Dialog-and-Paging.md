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

`answerOptions` builds a response listing your capabilities; add SDP to it before sending if you wish. DUM treats every OPTIONS as out of dialog, including one received during a call.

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
