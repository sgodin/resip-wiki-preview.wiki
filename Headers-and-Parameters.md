# Headers and parameters

Every header the stack knows has an **access token** (`h_...`) and every parameter a **parameter token** (`p_...`). `SipMessage::header` and `param` are overloaded on the token, so the return type is right without a cast. See [SIP messages and bodies](SIP-Messages-and-Bodies) for how to use them.

## Types

Each type is described, with examples, accessors and the headers and parameters that use it, in [Header and parameter value types](Header-Value-Types).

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
| `DateCategory`, `WarningCategory`, `RAckCategory`, `PrivacyCategory`, `IdentityCategory`, `GenericUri` | | `Date`, `Warning`, `RAck`, `Privacy`, `Identity`, `Call-Info` |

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
| Allow-Events | `h_AllowEvents` | `Tokens` | RFC 6665 (RFC 3265) |
| Answer-Mode | `h_AnswerMode` | `Token` | RFC 5373 |
| Authentication-Info | `h_AuthenticationInfo` | `Auth` | RFC 3261 |
| Authorization | `h_Authorizations` | `Auths` | RFC 3261 |
| Call-ID | `h_CallID` | `CallId` | RFC 3261 |
| Call-Info | `h_CallInfos` | `GenericUris` | RFC 3261 |
| Contact | `h_Contacts` | `NameAddrs` | RFC 3261 |
| Content-Disposition | `h_ContentDisposition` | `Token` | RFC 3261, RFC 2183 |
| Content-Encoding | `h_ContentEncoding` | `Token` | RFC 3261 |
| Content-ID | `h_ContentId` | `Token` | RFC 2045 |
| Content-Language | `h_ContentLanguages` | `Tokens` | RFC 3261 |
| Content-Length | `h_ContentLength` | `UInt32Category` | RFC 3261 |
| Content-Transfer-Encoding | `h_ContentTransferEncoding` | `StringCategory` | RFC 2045 (MIME) |
| Content-Type | `h_ContentType` | `Mime` | RFC 3261 |
| Cookie | `h_Cookies` | `StringCategories` | RFC 6265 |
| CSeq | `h_CSeq` | `CSeqCategory` | RFC 3261 |
| Date | `h_Date` | `DateCategory` | RFC 3261 |
| Diversion | `h_Diversions` | `NameAddrs` | RFC 5806 |
| Error-Info | `h_ErrorInfos` | `GenericUris` | RFC 3261 |
| Event | `h_Event` | `Token` | RFC 6665 (RFC 3265) |
| Expires | `h_Expires` | `ExpiresCategory` | RFC 3261 |
| Flow-Timer | `h_FlowTimer` | `UInt32Category` | RFC 5626 |
| From | `h_From` | `NameAddr` | RFC 3261 |
| History-Info | `h_HistoryInfos` | `NameAddrs` | RFC 7044 (RFC 4244) |
| Host | `h_Host` | `StringCategory` | RFC 9110 (HTTP; WebSocket handshake) |
| Identity | `h_Identitys` | `IdentityCategory` | RFC 8224 (RFC 4474) |
| Identity-Info | `h_IdentityInfo` | `GenericUri` | RFC 4474 (obsolete; RFC 8224 has no such header) |
| In-Reply-To | `h_InReplyTo` | `CallId` | RFC 3261 |
| Join | `h_Join` | `CallId` | RFC 3911 |
| Max-Forwards | `h_MaxForwards` | `UInt32Category` | RFC 3261 |
| MIME-Version | `h_MIMEVersion` | `Token` | RFC 3261 |
| Min-Expires | `h_MinExpires` | `UInt32Category` | RFC 3261 |
| Min-SE | `h_MinSE` | `ExpiresCategory` | RFC 4028 |
| Organization | `h_Organization` | `StringCategory` | RFC 3261 |
| Origin | `h_Origin` | `StringCategory` | RFC 6454 (WebSocket handshake) |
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
| Remote-Party-ID | `h_RemotePartyIds` | `NameAddrs` | Never an RFC: draft-ietf-sip-privacy-04. P-Asserted-Identity (RFC 3325) replaced it |
| Replaces | `h_Replaces` | `CallId` | RFC 3891 |
| Reply-To | `h_ReplyTo` | `NameAddr` | RFC 3261 |
| Request-Disposition | `h_RequestDispositions` | `Tokens` | RFC 3841 |
| Require | `h_Requires` | `Tokens` | RFC 3261 |
| Retry-After | `h_RetryAfter` | `UInt32Category` | RFC 3261 |
| Route | `h_Routes` | `NameAddrs` | RFC 3261 |
| RSeq | `h_RSeq` | `UInt32Category` | RFC 3262 |
| Sec-WebSocket-Accept | `h_SecWebSocketAccept` | `StringCategory` | RFC 6455 |
| Sec-WebSocket-Key | `h_SecWebSocketKey` | `StringCategory` | RFC 6455 |
| Sec-WebSocket-Key1 | `h_SecWebSocketKey1` | `StringCategory` | Obsolete WebSocket draft (hixie-76); RFC 6455 uses Sec-WebSocket-Key |
| Sec-WebSocket-Key2 | `h_SecWebSocketKey2` | `StringCategory` | Obsolete WebSocket draft (hixie-76); RFC 6455 uses Sec-WebSocket-Key |
| Security-Client | `h_SecurityClients` | `Tokens` | RFC 3329 |
| Security-Server | `h_SecurityServers` | `Tokens` | RFC 3329 |
| Security-Verify | `h_SecurityVerifies` | `Tokens` | RFC 3329 |
| Server | `h_Server` | `StringCategory` | RFC 3261 |
| Service-Route | `h_ServiceRoutes` | `NameAddrs` | RFC 3608 |
| Session-Expires | `h_SessionExpires` | `ExpiresCategory` | RFC 4028 |
| ShouldNotSeeThis | `h_RESIP_DO_NOT_USEs` | `StringCategories` | resip internal placeholder |
| SIP-ETag | `h_SIPETag` | `Token` | RFC 3903 |
| SIP-If-Match | `h_SIPIfMatch` | `Token` | RFC 3903 |
| Subject | `h_Subject` | `StringCategory` | RFC 3261 |
| Subscription-State | `h_SubscriptionState` | `Token` | RFC 6665 (RFC 3265) |
| Supported | `h_Supporteds` | `Tokens` | RFC 3261 |
| Target-Dialog | `h_TargetDialog` | `CallId` | RFC 4538 |
| Timestamp | `h_Timestamp` | `StringCategory` | RFC 3261 |
| To | `h_To` | `NameAddr` | RFC 3261 |
| Unsupported | `h_Unsupporteds` | `Tokens` | RFC 3261 |
| User-Agent | `h_UserAgent` | `StringCategory` | RFC 3261 |
| User-to-User | `h_UserToUsers` | `TokenOrQuotedStringCategorys` | RFC 7433 |
| Via | `h_Vias` | `Vias` | RFC 3261 |
| Warning | `h_Warnings` | `WarningCategorys` | RFC 3261 |
| WWW-Authenticate | `h_WWWAuthenticates` | `Auths` | RFC 3261 |

A header that is not in this table is an **extension header**: see [SIP messages and bodies](SIP-Messages-and-Bodies#headers-the-stack-does-not-know).

## Parameters

Which header types accept a parameter is listed in the last column. A parameter's type is the same wherever it appears, and the stack does not stop you from producing an unusual combination.

In a `NameAddr`, parameters may belong to the URI (inside `<>`) or to the header. Without angle brackets the grammar is ambiguous, and `maddr`, `ttl`, `user`, `method`, `lr` and `transport` are best set on the URI: `nameAddr.uri().param(p_lr)`.

| Parameter | Token | Value type | On | Defined by |
|---|---|---|---|---|
| `access-type` | `p_accessType` | `DataParameter` | Mime | RFC 2046 |
| `actor` | `p_actor` | `QuotedDataParameter` | NameAddr | RFC 3840 |
| `addTransport` | `p_addTransport` | `ExistsParameter` | Uri | resip internal |
| `alg` | `p_alg` | `DataParameter` | GenericUri | RFC 8224 |
| `algorithm` | `p_algorithm` | `DataParameter` | Auth | RFC 7616 (RFC 2617) |
| `app-id` | `p_appId` | `DataParameter` | Token | Early draft of RFC 6080; not in the RFC |
| `application` | `p_application` | `ExistsParameter` | NameAddr | RFC 3840 |
| `boundary` | `p_boundary` | `DataParameter` | Mime | RFC 2046 |
| `branch` | `p_branch` | `BranchParameter` | Via | RFC 3261 |
| `cause` | `p_cause` | `UInt32Parameter` | Token | RFC 3326 |
| `ccf` | `p_ccf` | `DataParameter` | Token | RFC 3455 |
| `cgi-3gpp` | `p_cgi3gpp` | `DataParameter` | Token | RFC 3455 |
| `charset` | `p_charset` | `DataParameter` | Mime | RFC 2045 |
| `cnonce` | `p_cnonce` | `QuotedDataParameter` | Auth | RFC 7616 (RFC 2617) |
| `comp` | `p_comp` | `DataParameter` | Uri, Via | RFC 3486 |
| `content` | `p_content` | `DataParameter` | TokenOrQuotedStringCategory | RFC 7433 |
| `control` | `p_control` | `ExistsParameter` | NameAddr | RFC 3840 |
| `counter` | `p_counter` | `UInt32Parameter` | NameAddr | RFC 5806 |
| `d-alg` | `p_dAlg` | `DataParameter` | Token | RFC 3329 |
| `d-qop` | `p_dQop` | `DataParameter` | Token | RFC 3329 |
| `d-ver` | `p_dVer` | `QuotedDataParameter` | Token | RFC 3329 |
| `data` | `p_data` | `ExistsParameter` | NameAddr | RFC 3840 |
| `description` | `p_description` | `QuotedDataParameter` | NameAddr | RFC 3840 |
| `directory` | `p_directory` | `DataParameter` | Mime | RFC 2046 |
| `document` | `p_document` | `DataParameter` | Token | Early draft of RFC 6080; not in the RFC |
| `domain` | `p_domain` | `QuotedDataParameter` | Auth | RFC 7616 (RFC 2617) |
| `duration` | `p_duration` | `UInt32Parameter` | Uri, UInt32Category | RFC 4240 |
| `early-only` | `p_earlyOnly` | `ExistsParameter` | CallID | RFC 3891 |
| `ecf` | `p_ecf` | `DataParameter` | Token | RFC 3455 |
| `effective-by` | `p_effectiveBy` | `UInt32Parameter` | Token | RFC 6080 |
| `encoding` | `p_encoding` | `DataParameter` | TokenOrQuotedStringCategory | RFC 7433 |
| `events` | `p_events` | `QuotedDataParameter` | NameAddr | RFC 3840 |
| `expiration` | `p_expiration` | `QuotedDataParameter` | Mime | RFC 2046 |
| `expires` | `p_expires` | `UInt32Parameter` | NameAddr, Token | RFC 3261 |
| `ext` | `p_extension` | `DataParameter` | Uri, Token | RFC 3966 |
| `extensions` | `p_extensions` | `QuotedDataParameter` | NameAddr | RFC 3840 |
| `filename` | `p_filename` | `DataParameter` | Token | RFC 2183 |
| `from-tag` | `p_fromTag` | `DataParameter` | Token, CallID | RFC 4235 |
| `gr` | `p_gr` | `ExistsOrDataParameter` | Uri | RFC 5627 |
| `handling` | `p_handling` | `DataParameter` | Token | RFC 3261 |
| `icid-generated-at` | `p_icidGeneratedAt` | `DataParameter` | Token | RFC 3455 |
| `icid-value` | `p_icidValue` | `DataParameter` | Token | RFC 3455 |
| `id` | `p_id` | `DataParameter` | Token | RFC 6665 (RFC 3265) |
| `index` | `p_index` | `DataParameter` | NameAddr | RFC 7044 (RFC 4244) |
| `info` | `p_info` | `UriParameter` | IdentityCategory | RFC 8224 |
| `isfocus` | `p_isFocus` | `ExistsParameter` | NameAddr | RFC 3840 |
| `language` | `p_language` | `QuotedDataParameter` | NameAddr | RFC 3840 |
| `limit` | `p_limit` | `UInt32Parameter` | NameAddr | RFC 5806 |
| `lr` | `p_lr` | `ExistsParameter` | Uri | RFC 3261 |
| `maddr` | `p_maddr` | `DataParameter` | Uri, Via | RFC 3261 |
| `method` | `p_method` | `DataParameter` | Uri | RFC 3261 |
| `methods` | `p_methods` | `QuotedDataParameter` | NameAddr | RFC 3840 |
| `micalg` | `p_micalg` | `DataParameter` | Mime | RFC 1847 |
| `mobility` | `p_mobility` | `QuotedDataParameter` | NameAddr | RFC 3840 |
| `mode` | `p_mode` | `DataParameter` | Mime | RFC 2046 |
| `model` | `p_model` | `QuotedDataParameter` | Token | RFC 6080 |
| `mp` | `p_mp` | `DataParameter` | NameAddr | RFC 7044 (RFC 4244) |
| `name` | `p_name` | `DataParameter` | Mime | RFC 2046 |
| `nc` | `p_nc` | `DataParameter` | Auth | RFC 7616 (RFC 2617) |
| `network-user` | `p_networkUser` | `DataParameter` | Token | Early draft of RFC 6080; not in the RFC |
| `nonce` | `p_nonce` | `QuotedDataParameter` | Auth | RFC 7616 (RFC 2617) |
| `np` | `p_np` | `DataParameter` | NameAddr | RFC 7044 (RFC 4244) |
| `ob` | `p_ob` | `ExistsParameter` | Uri | RFC 5626 |
| `opaque` | `p_opaque` | `QuotedDataParameter` | Auth | RFC 7616 (RFC 2617) |
| `orig-ioi` | `p_origIoi` | `DataParameter` | Token | RFC 3455 |
| `permission` | `p_permission` | `DataParameter` | Mime | RFC 2046 |
| `ppt` | `p_ppt` | `DataParameter` | GenericUri | RFC 8224 |
| `priority` | `p_priority` | `QuotedDataParameter` | NameAddr | RFC 3840 |
| `privacy` | `p_privacy` | `DataParameter` | NameAddr | RFC 5806 |
| `profile-type` | `p_profileType` | `DataParameter` | Token | RFC 6080 |
| `protocol` | `p_protocol` | `QuotedDataParameter` | Mime | RFC 1847 |
| `pub-gruu` | `p_pubGruu` | `QuotedDataParameter` | NameAddr | RFC 5627 |
| `purpose` | `p_purpose` | `DataParameter` | GenericUri, TokenOrQuotedStringCategory | RFC 3261 (Call-Info), RFC 7433 |
| `q` | `p_q` | `QValueParameter` | NameAddr, Token, Mime | RFC 3261 |
| `qop` | `p_qop` | `DataParameter` | Auth | RFC 7616 (RFC 2617) |
| `qop` | `p_qopOptions` | `DataParameter` | Auth | RFC 7616 (RFC 2617) |
| `rc` | `p_rc` | `DataParameter` | NameAddr | RFC 7044 (RFC 4244) |
| `realm` | `p_realm` | `QuotedDataParameter` | Auth | RFC 7616 (RFC 2617) |
| `reason` | `p_reason` | `DataParameter` | Token, NameAddr | RFC 3326, RFC 6665, RFC 5806 |
| `received` | `p_received` | `ReceivedParameter` | Via | RFC 3261 |
| `refresher` | `p_refresher` | `DataParameter` | ExpiresCategory | RFC 4028 |
| `reg-id` | `p_regid` | `UInt32Parameter` | NameAddr | RFC 5626 |
| `require` | `p_require` | `ExistsParameter` | Token | RFC 5373 |
| `response` | `p_response` | `QuotedDataParameter` | Auth | RFC 7616 (RFC 2617) |
| `retry-after` | `p_retryAfter` | `UInt32Parameter` | Token | RFC 6665 (RFC 3265) |
| `rinstance` | `p_rinstance` | `DataParameter` | Uri | Not standardized; used by resip and some other stacks |
| `rport` | `p_rport` | `RportParameter` | Via | RFC 3581 |
| `schemes` | `p_schemes` | `QuotedDataParameter` | NameAddr | RFC 3840 |
| `screen` | `p_screen` | `DataParameter` | NameAddr | RFC 5806 |
| `server` | `p_server` | `DataParameter` | Mime | RFC 2046 |
| `sigcomp-id` | `p_sigcompId` | `QuotedDataParameter` | Uri, Via | RFC 5049 |
| `+sip.instance` | `p_Instance` | `QuotedDataParameter` | NameAddr | RFC 5626 |
| `site` | `p_site` | `DataParameter` | Mime | RFC 2046 |
| `size` | `p_size` | `DataParameter` | Mime | RFC 2046 |
| `smime-type` | `p_smimeType` | `DataParameter` | Mime | RFC 8551 (RFC 2633) |
| `stale` | `p_stale` | `DataParameter` | Auth | RFC 7616 (RFC 2617) |
| `tag` | `p_tag` | `DataParameter` | NameAddr | RFC 3261 |
| `temp-gruu` | `p_tempGruu` | `QuotedDataParameter` | NameAddr | RFC 5627 |
| `term-ioi` | `p_termIoi` | `DataParameter` | Token | RFC 3455 |
| `text` | `p_text` | `ExistsOrDataParameter` | NameAddr, Token | RFC 3326, RFC 3840 |
| `to-tag` | `p_toTag` | `DataParameter` | Token, CallID | RFC 4235 |
| `transport` | `p_transport` | `DataParameter` | Uri | RFC 3261 |
| `ttl` | `p_ttl` | `UInt32Parameter` | Uri, Via | RFC 3261 |
| `type` | `p_type` | `QuotedDataParameter` | NameAddr | RFC 3840 |
| `uri` | `p_uri` | `QuotedDataParameter` | Auth | RFC 7616 (RFC 2617) |
| `url` | `p_url` | `QuotedDataParameter` | Mime | RFC 4483 |
| `user` | `p_user` | `DataParameter` | Uri | RFC 3261, RFC 4967 |
| `username` | `p_username` | `QuotedDataParameter` | Auth | RFC 7616 (RFC 2617) |
| `utran-cell-id-3gpp` | `p_utranCellId3gpp` | `DataParameter` | Token | RFC 3455 |
| `vendor` | `p_vendor` | `QuotedDataParameter` | Token | RFC 6080 |
| `version` | `p_version` | `QuotedDataParameter` | Token | RFC 6080 |
| `video` | `p_video` | `ExistsParameter` | NameAddr | RFC 3840 |
| `ws-src-ip` | `p_wsSrcIp` | `DataParameter` | Uri | resip internal (WebSocket) |
| `ws-src-port` | `p_wsSrcPort` | `UInt32Parameter` | Uri | resip internal (WebSocket) |

The value types are `DataParameter` and `QuotedDataParameter` (`Data`), `UInt32Parameter` (`uint32_t`), `ExistsParameter` (present or not), `ExistsOrDataParameter`, `QValueParameter`, and the special `BranchParameter`, `RportParameter` and `ReceivedParameter`.

A parameter not listed is an **extension parameter**: see [SIP messages and bodies](SIP-Messages-and-Bodies#headers-the-stack-does-not-know). To add either kind to the stack itself, see [Extending the stack](Extending-the-Stack).

*The tables were generated from `HeaderTypes.hxx` and `ParameterTypes.hxx`.*
