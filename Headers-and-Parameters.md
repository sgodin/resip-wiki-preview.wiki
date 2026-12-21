# Headers and parameters

Every header the stack knows has an **access token** (`h_...`) and every parameter a **parameter token** (`p_...`). `SipMessage::header` and `param` are overloaded on the token, so the return type is right without a cast. See [SIP messages](SIP-Messages) for how to use them.

## Types

| Type | Holds | Used by (for example) |
|---|---|---|
| `NameAddr` | Optional display name, a `Uri`, parameters | `To`, `From`, `Contact`, `Route` |
| `Token` | A token with parameters: `value()` | `Event`, `Supported`, `Subscription-State` |
| `Mime` | `type()`/`subType()` | `Content-Type`, `Accept` |
| `Auth` | Scheme and parameters | `Authorization`, `WWW-Authenticate` |
| `Via` | Protocol, transport, sent-by | `Via` |
| `CallId` | `value()` | `Call-ID`, `Replaces`, `Join` |
| `CSeqCategory` | `sequence()`, `method()` | `CSeq` |
| `StringCategory` | Free text: `value()` | `Subject`, `Server`, `User-Agent` |
| `UInt32Category` | `value()` | `Max-Forwards`, `Min-Expires`, `Retry-After` |
| `ExpiresCategory` | `value()` | `Expires`, `Session-Expires` |
| `DateCategory`, `WarningCategory`, `RAckCategory`, `PrivacyCategory`, `GenericUri` | | `Date`, `Warning`, `RAck`, `Privacy`, `Call-Info` |

The request line and status line are reached the same way, with `h_RequestLine` and `h_StatusLine`.

A plural type (`NameAddrs`, `Tokens`, ...) is an STL-like container, used for headers that can appear more than once.

## Headers

The token is `h_` followed by the header name without dashes, plural for multiple-value headers. Watch for `h_AllowEvents`, `h_SecurityVerifies`, `h_Privacies` and `h_CallID`. When in doubt, use this table.

| Header | Token | Type | Defined by |
|---|---|---|---|
| Accept | `h_Accepts` | `Mimes` | RFC 3261 |
| Accept-Contact | `h_AcceptContacts` | `NameAddrs` | RFC 3841 |
| Accept-Encoding | `h_AcceptEncodings` | `Tokens` | RFC 3261 |
| Accept-Language | `h_AcceptLanguages` | `Tokens` | RFC 3261 |
| Alert-Info | `h_AlertInfos` | `GenericUris` | RFC 3261 |
| Allow | `h_Allows` | `Tokens` | RFC 3261 |
| Allow-Events | `h_AllowEvents` | `Tokens` | RFC 3265 |
| Answer-Mode | `h_AnswerMode` | `Token` | RFC 5373 |
| Authentication-Info | `h_AuthenticationInfo` | `Auth` | RFC 3261 |
| Authorization | `h_Authorizations` | `Auths` | RFC 3261 |
| Call-ID | `h_CallID` | `CallId` | RFC 3261 |
| Call-Info | `h_CallInfos` | `GenericUris` | RFC 3261 |
| Contact | `h_Contacts` | `NameAddrs` | RFC 3261 |
| Content-Disposition | `h_ContentDisposition` | `Token` | RFC ? |
| Content-Encoding | `h_ContentEncoding` | `Token` | RFC ? |
| Content-ID | `h_ContentId` | `Token` | RFC 2045 |
| Content-Language | `h_ContentLanguages` | `Tokens` | RFC ? |
| Content-Length | `h_ContentLength` | `UInt32Category` | RFC 3261 |
| Content-Transfer-Encoding | `h_ContentTransferEncoding` | `StringCategory` | RFC ? |
| Content-Type | `h_ContentType` | `Mime` | RFC 3261 |
| Cookie | `h_Cookies` | `StringCategories` | RFC 6265 |
| CSeq | `h_CSeq` | `CSeqCategory` | RFC 3261 |
| Date | `h_Date` | `DateCategory` | RFC 3261 |
| Diversion | `h_Diversions` | `NameAddrs` | RFC 5806 |
| Error-Info | `h_ErrorInfos` | `GenericUris` | RFC 3261 |
| Event | `h_Event` | `Token` | RFC 3265 |
| Expires | `h_Expires` | `ExpiresCategory` | RFC 3261 |
| Flow-Timer | `h_FlowTimer` | `UInt32Category` | RFC 5626 |
| From | `h_From` | `NameAddr` | RFC 3261 |
| History-Info | `h_HistoryInfos` | `NameAddrs` | RFC 4244 |
| Host | `h_Host` | `StringCategory` | draft-hixie- thewebsocketprotocol-76 |
| Identity | `h_Identity` | `StringCategory` | RFC 4474 |
| Identity-Info | `h_IdentityInfo` | `GenericUri` | RFC 4474 |
| In-Reply-To | `h_InReplyTo` | `CallId` | RFC 3261 |
| Join | `h_Join` | `CallId` | RFC 3911 |
| Max-Forwards | `h_MaxForwards` | `UInt32Category` | RFC 3261 |
| MIME-Version | `h_MIMEVersion` | `Token` | RFC 3261 |
| Min-Expires | `h_MinExpires` | `UInt32Category` | RFC 3261 |
| Min-SE | `h_MinSE` | `ExpiresCategory` | RFC 4028 |
| Organization | `h_Organization` | `StringCategory` | RFC 3261 |
| Origin | `h_Origin` | `StringCategory` | draft-hixie- thewebsocketprotocol-76 |
| P-Access-Network-Info | `h_PAccessNetworkInfos` | `Tokens` | RFC 7315 |
| P-Asserted-Identity | `h_PAssertedIdentitys` | `NameAddrs` | RFC 3325 |
| P-Associated-URI | `h_PAssociatedUris` | `NameAddrs` | RFC 3455 |
| P-Called-Party-ID | `h_PCalledPartyId` | `NameAddr` | RFC 3455 |
| P-Charging-Function-Addresses | `h_PChargingFunctionAddresses` | `Token` | RFC 3455 |
| P-Charging-Vector | `h_PChargingVector` | `Token` | RFC 3455 |
| P-Media-Authorization | `h_PMediaAuthorizations` | `Tokens` | RFC 3313 |
| P-Preferred-Identity | `h_PPreferredIdentitys` | `NameAddrs` | RFC 3325 |
| P-Visited-Network-ID | `h_PVisitedNetworkIDs` | `TokenOrQuotedStringCategorys` | RFC 3455 |
| Path | `h_Paths` | `NameAddrs` | RFC 3327 |
| Priority | `h_Priority` | `Token` | RFC 3261 |
| Priv-Answer-Mode | `h_PrivAnswerMode` | `Token` | RFC 5373 |
| Privacy | `h_Privacies` | `PrivacyCategories` | RFC 3323 |
| Proxy-Authenticate | `h_ProxyAuthenticates` | `Auths` | RFC 3261 |
| Proxy-Authorization | `h_ProxyAuthorizations` | `Auths` | RFC 3261 |
| Proxy-Require | `h_ProxyRequires` | `Tokens` | RFC 3261 |
| RAck | `h_RAck` | `RAckCategory` | RFC 3262 |
| Reason | `h_Reasons` | `Tokens` | RFC 3326 |
| Record-Route | `h_RecordRoutes` | `NameAddrs` | RFC 3261 |
| Refer-Sub | `h_ReferSub` | `Token` | RFC 4488 |
| Refer-To | `h_ReferTo` | `NameAddr` | RFC 3515 |
| Referred-By | `h_ReferredBy` | `NameAddr` | RFC 3892 |
| Reject-Contact | `h_RejectContacts` | `NameAddrs` | RFC 3841 |
| Remote-Party-ID | `h_RemotePartyIds` | `NameAddrs` | draft-ietf-sip-privacy-04 |
| Replaces | `h_Replaces` | `CallId` | RFC 3891 |
| Reply-To | `h_ReplyTo` | `NameAddr` | RFC 3261 |
| Request-Disposition | `h_RequestDispositions` | `Tokens` | RFC 3841 |
| Require | `h_Requires` | `Tokens` | RFC 3261 |
| Retry-After | `h_RetryAfter` | `UInt32Category` | RFC 3261 |
| Route | `h_Routes` | `NameAddrs` | RFC 3261 |
| RSeq | `h_RSeq` | `UInt32Category` | RFC 3262 |
| Sec-WebSocket-Accept | `h_SecWebSocketAccept` | `StringCategory` | RFC 6455 |
| Sec-WebSocket-Key | `h_SecWebSocketKey` | `StringCategory` | RFC 6455 |
| Sec-WebSocket-Key1 | `h_SecWebSocketKey1` | `StringCategory` | draft-hixie- thewebsocketprotocol-76 |
| Sec-WebSocket-Key2 | `h_SecWebSocketKey2` | `StringCategory` | draft-hixie- thewebsocketprotocol-76 |
| Security-Client | `h_SecurityClients` | `Tokens` | RFC 3329 |
| Security-Server | `h_SecurityServers` | `Tokens` | RFC 3329 |
| Security-Verify | `h_SecurityVerifies` | `Tokens` | RFC 3329 |
| Server | `h_Server` | `StringCategory` | RFC 3261 |
| Service-Route | `h_ServiceRoutes` | `NameAddrs` | RFC 3608 |
| Session-Expires | `h_SessionExpires` | `ExpiresCategory` | RFC 4028 |
| ShouldNotSeeThis | `h_RESIP_DO_NOT_USEs` | `StringCategories` | N/A |
| SIP-ETag | `h_SIPETag` | `Token` | RFC 3903 |
| SIP-If-Match | `h_SIPIfMatch` | `Token` | RFC 3903 |
| Subject | `h_Subject` | `StringCategory` | RFC 3261 |
| Subscription-State | `h_SubscriptionState` | `Token` | RFC 3265 |
| Supported | `h_Supporteds` | `Tokens` | RFC 3261 |
| Target-Dialog | `h_TargetDialog` | `CallId` | RFC 4538 |
| Timestamp | `h_Timestamp` | `StringCategory` | RFC 3261 |
| To | `h_To` | `NameAddr` | RFC 3261 |
| Unsupported | `h_Unsupporteds` | `Tokens` | RFC 3261 |
| User-Agent | `h_UserAgent` | `StringCategory` | RFC 3261 |
| User-to-User | `h_UserToUsers` | `TokenOrQuotedStringCategorys` | draft-ietf-cuss-sip-uui-17 |
| Via | `h_Vias` | `Vias` | RFC 3261 |
| Warning | `h_Warnings` | `WarningCategorys` | RFC 3261 |
| WWW-Authenticate | `h_WWWAuthenticates` | `Auths` | RFC 3261 |

A header that is not in this table is an **extension header**: see [SIP messages](SIP-Messages#headers-the-stack-does-not-know).

## Parameters

Which header types accept a parameter is listed in the last column. A parameter's type is the same wherever it appears, and the stack does not stop you from producing an unusual combination.

In a `NameAddr`, parameters may belong to the URI (inside `<>`) or to the header. Without angle brackets the grammar is ambiguous, and `maddr`, `ttl`, `user`, `method`, `lr` and `transport` are best set on the URI: `nameAddr.uri().param(p_lr)`.

| Parameter | Token | Value type | On |
|---|---|---|---|
| `access-type` | `p_accessType` | `DataParameter` | Mime |
| `actor` | `p_actor` | `QuotedDataParameter` | NameAddr |
| `addTransport` | `p_addTransport` | `ExistsParameter` | Uri |
| `alg` | `p_alg` | `DataParameter` | GenericUri |
| `algorithm` | `p_algorithm` | `DataParameter` | Auth |
| `app-id` | `p_appId` | `DataParameter` | Token |
| `application` | `p_application` | `ExistsParameter` | NameAddr |
| `boundary` | `p_boundary` | `DataParameter` | Mime |
| `branch` | `p_branch` | `BranchParameter` | Via |
| `cause` | `p_cause` | `UInt32Parameter` | Token |
| `ccf` | `p_ccf` | `DataParameter` | Token |
| `cgi-3gpp` | `p_cgi3gpp` | `DataParameter` | Token |
| `charset` | `p_charset` | `DataParameter` | Mime |
| `cnonce` | `p_cnonce` | `QuotedDataParameter` | Auth |
| `comp` | `p_comp` | `DataParameter` | Uri, Via |
| `content` | `p_content` | `DataParameter` | TokenOrQuotedStringCategory |
| `control` | `p_control` | `ExistsParameter` | NameAddr |
| `counter` | `p_counter` | `UInt32Parameter` | NameAddr |
| `d-alg` | `p_dAlg` | `DataParameter` | Token |
| `d-qop` | `p_dQop` | `DataParameter` | Token |
| `d-ver` | `p_dVer` | `QuotedDataParameter` | Token |
| `data` | `p_data` | `ExistsParameter` | NameAddr |
| `description` | `p_description` | `QuotedDataParameter` | NameAddr |
| `directory` | `p_directory` | `DataParameter` | Mime |
| `document` | `p_document` | `DataParameter` | Token |
| `domain` | `p_domain` | `QuotedDataParameter` | Auth |
| `duration` | `p_duration` | `UInt32Parameter` | Uri, UInt32Category |
| `early-only` | `p_earlyOnly` | `ExistsParameter` | CallID |
| `ecf` | `p_ecf` | `DataParameter` | Token |
| `effective-by` | `p_effectiveBy` | `UInt32Parameter` | Token |
| `encoding` | `p_encoding` | `DataParameter` | TokenOrQuotedStringCategory |
| `events` | `p_events` | `QuotedDataParameter` | NameAddr |
| `expiration` | `p_expiration` | `QuotedDataParameter` | Mime |
| `expires` | `p_expires` | `UInt32Parameter` | NameAddr, Token |
| `ext` | `p_extension` | `DataParameter` | Uri, Token |
| `extensions` | `p_extensions` | `QuotedDataParameter` | NameAddr |
| `filename` | `p_filename` | `DataParameter` | Token |
| `from-tag` | `p_fromTag` | `DataParameter` | Token, CallID |
| `gr` | `p_gr` | `ExistsOrDataParameter` | Uri |
| `handling` | `p_handling` | `DataParameter` | Token |
| `icid-generated-at` | `p_icidGeneratedAt` | `DataParameter` | Token |
| `icid-value` | `p_icidValue` | `DataParameter` | Token |
| `id` | `p_id` | `DataParameter` | Token |
| `index` | `p_index` | `DataParameter` | NameAddr |
| `info` | `p_info` | `UriParameter` | IdentityCategory |
| `isfocus` | `p_isFocus` | `ExistsParameter` | NameAddr |
| `language` | `p_language` | `QuotedDataParameter` | NameAddr |
| `limit` | `p_limit` | `UInt32Parameter` | NameAddr |
| `lr` | `p_lr` | `ExistsParameter` | Uri |
| `maddr` | `p_maddr` | `DataParameter` | Uri, Via |
| `method` | `p_method` | `DataParameter` | Uri |
| `methods` | `p_methods` | `QuotedDataParameter` | NameAddr |
| `micalg` | `p_micalg` | `DataParameter` | Mime |
| `mobility` | `p_mobility` | `QuotedDataParameter` | NameAddr |
| `mode` | `p_mode` | `DataParameter` | Mime |
| `model` | `p_model` | `QuotedDataParameter` | Token |
| `mp` | `p_mp` | `DataParameter` | NameAddr |
| `name` | `p_name` | `DataParameter` | Mime |
| `nc` | `p_nc` | `DataParameter` | Auth |
| `network-user` | `p_networkUser` | `DataParameter` | Token |
| `nonce` | `p_nonce` | `QuotedDataParameter` | Auth |
| `np` | `p_np` | `DataParameter` | NameAddr |
| `ob` | `p_ob` | `ExistsParameter` | Uri |
| `opaque` | `p_opaque` | `QuotedDataParameter` | Auth |
| `orig-ioi` | `p_origIoi` | `DataParameter` | Token |
| `permission` | `p_permission` | `DataParameter` | Mime |
| `ppt` | `p_ppt` | `DataParameter` | GenericUri |
| `priority` | `p_priority` | `QuotedDataParameter` | NameAddr |
| `privacy` | `p_privacy` | `DataParameter` | NameAddr |
| `profile-type` | `p_profileType` | `DataParameter` | Token |
| `protocol` | `p_protocol` | `QuotedDataParameter` | Mime |
| `pub-gruu` | `p_pubGruu` | `QuotedDataParameter` | NameAddr |
| `purpose` | `p_purpose` | `DataParameter` | GenericUri, TokenOrQuotedStringCategory |
| `q` | `p_q` | `QValueParameter` | NameAddr, Token, Mime |
| `qop` | `p_qop` | `DataParameter` | Auth |
| `qop` | `p_qopOptions` | `DataParameter` | Auth |
| `rc` | `p_rc` | `DataParameter` | NameAddr |
| `realm` | `p_realm` | `QuotedDataParameter` | Auth |
| `reason` | `p_reason` | `DataParameter` | Token, NameAddr |
| `received` | `p_received` | `ReceivedParameter` | Via |
| `refresher` | `p_refresher` | `DataParameter` | ExpiresCategory |
| `reg-id` | `p_regid` | `UInt32Parameter` | NameAddr |
| `require` | `p_require` | `ExistsParameter` | Token |
| `response` | `p_response` | `QuotedDataParameter` | Auth |
| `retry-after` | `p_retryAfter` | `UInt32Parameter` | Token |
| `rinstance` | `p_rinstance` | `DataParameter` | Uri |
| `rport` | `p_rport` | `RportParameter` | Via |
| `schemes` | `p_schemes` | `QuotedDataParameter` | NameAddr |
| `screen` | `p_screen` | `DataParameter` | NameAddr |
| `server` | `p_server` | `DataParameter` | Mime |
| `sigcomp-id` | `p_sigcompId` | `QuotedDataParameter` | Uri, Via |
| `+sip.instance` | `p_Instance` | `QuotedDataParameter` | NameAddr |
| `site` | `p_site` | `DataParameter` | Mime |
| `size` | `p_size` | `DataParameter` | Mime |
| `smime-type` | `p_smimeType` | `DataParameter` | Mime |
| `stale` | `p_stale` | `DataParameter` | Auth |
| `tag` | `p_tag` | `DataParameter` | NameAddr |
| `temp-gruu` | `p_tempGruu` | `QuotedDataParameter` | NameAddr |
| `term-ioi` | `p_termIoi` | `DataParameter` | Token |
| `text` | `p_text` | `ExistsOrDataParameter` | NameAddr, Token |
| `to-tag` | `p_toTag` | `DataParameter` | Token, CallID |
| `transport` | `p_transport` | `DataParameter` | Uri |
| `ttl` | `p_ttl` | `UInt32Parameter` | Uri, Via |
| `type` | `p_type` | `QuotedDataParameter` | NameAddr |
| `uri` | `p_uri` | `QuotedDataParameter` | Auth |
| `url` | `p_url` | `QuotedDataParameter` | Mime |
| `user` | `p_user` | `DataParameter` | Uri |
| `username` | `p_username` | `QuotedDataParameter` | Auth |
| `utran-cell-id-3gpp` | `p_utranCellId3gpp` | `DataParameter` | Token |
| `vendor` | `p_vendor` | `QuotedDataParameter` | Token |
| `version` | `p_version` | `QuotedDataParameter` | Token |
| `video` | `p_video` | `ExistsParameter` | NameAddr |
| `ws-src-ip` | `p_wsSrcIp` | `DataParameter` | Uri |
| `ws-src-port` | `p_wsSrcPort` | `UInt32Parameter` | Uri |

The value types are `DataParameter` and `QuotedDataParameter` (`Data`), `UInt32Parameter` (`uint32_t`), `ExistsParameter` (present or not), `ExistsOrDataParameter`, `QValueParameter`, and the special `BranchParameter`, `RportParameter` and `ReceivedParameter`.

A parameter not listed is an **extension parameter**: see [SIP messages](SIP-Messages#headers-the-stack-does-not-know). To add either kind to the stack itself, see [Extending the stack](Extending-the-Stack).

*The tables were generated from `HeaderTypes.hxx` and `ParameterTypes.hxx`.*
