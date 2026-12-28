# Reference
## Auth
<details><summary><code>client.auth.getToken(request) -> TokenResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.auth().getToken(
    GetTokenRequest
        .builder()
        .clientId("client_id")
        .clientSecret("client_secret")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**kardTargetIssuer:** `Optional<String>` — (Beta) Target issuer ID for partners managing multiple issuers on the Kard platform. When set, the auth token will be scoped to this specific issuer. Required if you manage more than one issuer; omit if you operate a single issuer integration.
    
</dd>
</dl>

<dl>
<dd>

**clientId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**clientSecret:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Files
<details><summary><code>client.files.getMetadata(organizationId) -> GetFilesMetadataResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves metadata for files associated with a specific issuer/organization.
This endpoint supports pagination and sorting options to efficiently navigate
through potentially large sets of file metadata.
<b>Required scopes:</b> `files.read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.files().getMetadata(
    "organization-123",
    GetFilesMetadataRequest
        .builder()
        .sort(
            Arrays.asList(FilesMetadataSortOptions.SENT_DATE_DESC)
        )
        .pageSize(5)
        .filterDateFrom("2026-08-01T00:00:00Z")
        .filterDateTo("2026-08-31T23:59:59Z")
        .filterFileType(FileType.PAYOUT_RECONCILIATION_FILE)
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**filterDateFrom:** `Optional<String>` — Start of the range, applied to the file's original send date (`sentAt`), which a regenerated file keeps (format ISO8601). If not provided, defaults to current date minus 1 month.
    
</dd>
</dl>

<dl>
<dd>

**filterDateTo:** `Optional<String>` — End of the range, applied to the file's original send date (`sentAt`), which a regenerated file keeps (format ISO8601). If not provided, defaults to current date.
    
</dd>
</dl>

<dl>
<dd>

**filterFileType:** `Optional<FileType>` — File type to return. `payoutReconciliationFile` and its deprecated alias `monthlyReconciliationFile` return the same files; `type` on each record echoes the name used in the filter.
    
</dd>
</dl>

<dl>
<dd>

**pageSize:** `Optional<Integer>` — Number of items per page. Defaults to 10 if not specified and maximum value allowed 100 items per page.
    
</dd>
</dl>

<dl>
<dd>

**pageAfter:** `Optional<String>` — Cursor for forward pagination (next page).
    
</dd>
</dl>

<dl>
<dd>

**pageBefore:** `Optional<String>` — Cursor for backward pagination (previous page).
    
</dd>
</dl>

<dl>
<dd>

**sort:** `Optional<FilesMetadataSortOptions>` — If provided, response will be sorted by the specified fields. Defaults to descending sentDate, equivalent to "-sentDate"
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Organizations
<details><summary><code>client.organizations.get() -> ExternalOrganizationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve organization details for the authenticated issuer
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organizations().get();
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Ping
<details><summary><code>client.ping.ping() -> PingResponseObject</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Call this endpoint to verify network connectivity and service availability.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.ping().ping();
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Transactions
<details><summary><code>client.transactions.create(organizationId, request) -> TransactionsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Call this endpoint to send all transactions made by all your enrolled users in your rewards program. The request body will depend on the transaction type.<br/>
Please use the correct type when calling the endpoint:
- `transaction`: These incoming transactions will be processed and matched by the Kard system. Learn more about the [Transaction CLO Matching](https://github.com/kard-financial/kard-postman#c-transaction-clo-matching) flow here.
- `coreTransaction`: For transactions from core banking systems with limited card-level data.<br/>

<b>Required scopes:</b> `transaction:write`<br/>
<b>Note:</b> `Maximum of 500 transactions can be created per request`.<br/>
<b>Partial acceptance:</b> when ingestion is over capacity, the transactions that could not be queued come back as `429` items in a `207` response, and the rest of the batch is queued. Send only those again, with the same `id`, after the `Retry-After` header. If none of the batch could be queued, the whole response is a `429` that lists each transaction. See [Rate Limits](/2024-10-01/api/integration-guides/rate-limits#partially-accepted-batches).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.transactions().create(
    "organization-123",
    TransactionsRequestBody
        .builder()
        .data(
            Arrays.asList(
                Transactions.transaction(
                    TransactionsRequest
                        .builder()
                        .id("309rjfoincor3icno3rind093cdow3jciwjdwcm")
                        .attributes(
                            TransactionsAttributes
                                .builder()
                                .userId("6FHt5b6Fnp0qdomMEy5AN6PXcSJIeX69")
                                .amount(1000)
                                .status(TransactionStatus.APPROVED)
                                .currency("USD")
                                .description("ADVANCEAUTO")
                                .cardBin("123456")
                                .cardLastFour("4321")
                                .direction(DirectionType.DEBIT)
                                .paymentType(TransactionPaymentType.CARD)
                                .transactionId("2467de37-cbdc-416d-a359-75de87bfffb0")
                                .subtotal(800)
                                .description2("ADVANCEAUTO")
                                .mcc("1234")
                                .authorizationDate(OffsetDateTime.parse("2021-07-02T17:47:06Z"))
                                .merchant(
                                    Merchant
                                        .builder()
                                        .name("ADVANCEAUTO")
                                        .id("12345678901234567")
                                        .addrStreet("125 Main St")
                                        .addrCity("Philadelphia")
                                        .addrState(States.PA)
                                        .addrZipcode("19147")
                                        .addrCountry("United States")
                                        .latitude("37.9419429")
                                        .longitude("-73.1446869")
                                        .storeId("12345")
                                        .build()
                                )
                                .authorizationCode("123456")
                                .retrievalReferenceNumber("100804333919")
                                .systemTraceAuditNumber("333828")
                                .acquirerReferenceNumber("1234567890123456789012345678")
                                .classification(TransactionClassification.PURCHASE)
                                .cardProductId("1234567890123456789012345678")
                                .processorMids(
                                    ProcessorMid.visa(
                                        VisaMid
                                            .builder()
                                            .mids(
                                                VisaMidDetails
                                                    .builder()
                                                    .vmid("12345678901")
                                                    .vsid("12345678")
                                                    .build()
                                            )
                                            .build()
                                    )
                                )
                                .build()
                        )
                        .build()
                )
            )
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**data:** `List<Transactions>` 

Discriminated union representing the request body for submitting a transaction.
Use `type` to distinguish between the two:
- `transaction`: For transactions requiring processing and matching by the Kard system.
- `coreTransaction`: For transactions from core banking systems with limited card-level data.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.transactions.createFraudMarkers(organizationId, request) -> FraudulentTransactionObject</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Call this endpoint to flag a submitted transaction as fraudulent. This will prevent it from being rewarded.<br/>

<b>Required scopes:</b>&nbsp;&nbsp;`transaction:write`<br/>
<b>Note:</b> `Maximum of 500 fraudulent transactions can be created per request`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.transactions().createFraudMarkers(
    "organization-123",
    FraudulentTransactionRequestBody
        .builder()
        .data(
            Arrays.asList(
                FraudulentTransactionData
                    .builder()
                    .id("myTxnId12345")
                    .type("fraudulentTransaction")
                    .attributes(
                        FraudulentTransactionAttributes
                            .builder()
                            .userId("userId123")
                            .build()
                    )
                    .build()
            )
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**data:** `List<FraudulentTransactionData>` — List of fraudulent transactions to report
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.transactions.createAudits(organizationId, userId, request) -> CreateAuditResponseBody</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Call this endpoint to request that a particular transaction be audited further by the Kard system, in the event of a missing cashback claim, incorrect cashback amount claim or other mis-match claims.<br/>
<b>Required scopes:</b> `audit:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.transactions().createAudits(
    "organization-123",
    "user-123",
    CreateAuditRequestBody
        .builder()
        .data(
            Arrays.asList(
                CreateAuditRequestDataUnion.audit(
                    AuditRequestData
                        .builder()
                        .attributes(
                            AuditAttributes
                                .builder()
                                .auditCode(8001)
                                .merchantName("Caribbean Goodness")
                                .auditDescription("duplicate transaction")
                                .transactionId("issuerTransaction123")
                                .build()
                        )
                        .build()
                )
            )
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**userId:** `String` — The ID of the user as defined on the issuers system
    
</dd>
</dl>

<dl>
<dd>

**data:** `List<CreateAuditRequestDataUnion>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.transactions.createBulkTransactionsUploadUrl(organizationId, request) -> CreateFileUploadUrlResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Generates up to 10 presigned PUT URLs for uploading JSONL transaction files (up to 5GB each) directly
to storage. Each URL is valid for 15 minutes. Use the returned URL to upload the file via an HTTP PUT request with the
binary file content as the body. If a URL expires before the upload completes, you must request a new one.
Files can be uploaded as plain JSONL or as a gzip-compressed file.
Supports both `incomingTransactionsFile` for daily transaction ingestion and `historicalTransactionsFile` for historical transaction ingestion. See the [Historical Transaction Uploads](/2024-10-01/api/integration-guides/historical-transaction-uploads) integration guide for details on the historical flow.
<b>Required scopes:</b> `files:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.transactions().createBulkTransactionsUploadUrl(
    "organization-123",
    CreateFileUploadRequestBody
        .builder()
        .data(
            Arrays.asList(
                CreateFileUploadData
                    .builder()
                    .type(FileUploadType.INCOMING_TRANSACTIONS_FILE)
                    .attributes(
                        CreateFileUploadAttributes
                            .builder()
                            .filename("transaction_12345.jsonl")
                            .build()
                    )
                    .build(),
                CreateFileUploadData
                    .builder()
                    .type(FileUploadType.INCOMING_TRANSACTIONS_FILE)
                    .attributes(
                        CreateFileUploadAttributes
                            .builder()
                            .filename("transaction_67890.jsonl")
                            .build()
                    )
                    .build()
            )
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**data:** `List<CreateFileUploadData>` — List of file upload requests (1–10 items per request).
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.transactions.getEarnedRewards(organizationId, userId) -> GetEarnedRewardsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve rewarded transaction history for a specific user. By default this returns only SETTLED transactions within the last 12 months regardless of payment status. Pass `filter[range]` to narrow the window to the last 6 months (`6M`), last 3 months (`3M`), or year to date (`YTD`). Pass `filter[paidInFullOnly]=true` to restrict the response to matched transactions that have been paid in full to the issuer (`paidToIssuer` is `PAID_IN_FULL`).
<br/>
<b>Required scopes:</b> `transaction:read`
<br/>
<b>Query Limit:</b> Maximum of 12 months of transaction data can be queried.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.transactions().getEarnedRewards(
    "org-123",
    "user-456",
    GetEarnedRewardsRequest
        .builder()
        .pageSize(10)
        .filterStatus(RewardedTransactionStatus.APPROVED)
        .include("merchant,offer.category")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**userId:** `String` — The ID of the user as defined on the issuers system
    
</dd>
</dl>

<dl>
<dd>

**pageAfter:** `Optional<String>` — Cursor for next page (base64-encoded timestamp + transaction ID)
    
</dd>
</dl>

<dl>
<dd>

**pageBefore:** `Optional<String>` — Cursor for previous page (base64-encoded timestamp + transaction ID)
    
</dd>
</dl>

<dl>
<dd>

**pageSize:** `Optional<Integer>` — Number of results per page
    
</dd>
</dl>

<dl>
<dd>

**filterStatus:** `Optional<RewardedTransactionStatus>` — Filter by transaction status. Supported values are `APPROVED` and `SETTLED`. Defaults to `SETTLED` when omitted. When `APPROVED` is specified, only approved transactions that do not yet have a corresponding settled transaction are returned.
    
</dd>
</dl>

<dl>
<dd>

**filterPaidInFullOnly:** `Optional<Boolean>` — When `true`, only return transactions that have been paid in full to the issuer (`paidToIssuer` is `PAID_IN_FULL`). By default (`false`), any matched transaction is returned regardless of payment status. This also controls whether unpaid transactions contribute to `lifetimeRewardsInCents`. Has no effect on `APPROVED` transactions, which are always returned when requested.
    
</dd>
</dl>

<dl>
<dd>

**filterRange:** `Optional<EarnedRewardsRange>` — Time window for the returned transactions, ending now. Supported values are `12M`, `6M`, `3M`, and `YTD` (since January 1 of the current year). Defaults to `12M` when omitted. Also scopes `lifetimeRewardsInCents`, so the meta total always matches the returned rows.
    
</dd>
</dl>

<dl>
<dd>

**include:** `Optional<String>` — Comma-separated list of related resources to include in the response. Supported values are `merchant`, `offer` and `offer.category`. `offer.category` is a relationship path: it includes each offer's category, and the offers themselves, which then link to their category under `relationships`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Users
<details><summary><code>client.users.create(organizationId, request) -> CreateUsersObject</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Call this endpoint to enroll a specified user into your rewards program.<br/>

<b>Required scopes:</b>&nbsp;&nbsp;`user:write`<br/>
<b>Note:</b> `Maximum of 100 users can be created per request`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.users().create(
    "organization-123",
    CreateUsersObject
        .builder()
        .data(
            Arrays.asList(
                UserRequestDataUnion.user(
                    UserRequestData
                        .builder()
                        .id("1234567890")
                        .attributes(
                            UserRequestAttributes
                                .builder()
                                .enrolledRewards(
                                    Arrays.asList(EnrolledRewardsType.CARDLINKED)
                                )
                                .email("user@example.com")
                                .hashedEmail("a94a8fe5ccb19ba61c4c0873d391e987982fbbd3e2d8a5b76e45a1d4c4e2e3a1")
                                .birthYear("1990")
                                .historicalTransactionsSent(true)
                                .phoneNumbers(
                                    Optional.of(
                                        Arrays.asList(
                                            PhoneNumber
                                                .builder()
                                                .number("+14155552671")
                                                .type(PhoneNumberType.MOBILE)
                                                .build(),
                                            PhoneNumber
                                                .builder()
                                                .number("+12125550188")
                                                .type(PhoneNumberType.HOME)
                                                .build()
                                        )
                                    )
                                )
                                .postalCodes(
                                    Optional.of(
                                        Arrays.asList(
                                            PostalCode
                                                .builder()
                                                .code("11238")
                                                .type(PostalCodeType.PHYSICAL)
                                                .build(),
                                            PostalCode
                                                .builder()
                                                .code("10028")
                                                .type(PostalCodeType.BILLING)
                                                .build()
                                        )
                                    )
                                )
                                .federatedUserId("9876543210")
                                .build()
                        )
                        .build()
                )
            )
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**request:** `CreateUsersObject` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.get(organizationId, userId) -> UserResponseObject</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Call this endpoint to fetch the details on a specified user.<br/>
<br/>
<b>Required scopes:</b>&nbsp;&nbsp;`user:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.users().get("organization-123", "user-123");
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.update(organizationId, userId, request) -> UserResponseObject</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Call this endpoint to update the details on a specified user.<br/>

<b>Required scopes:</b> `user:update`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.users().update(
    "organization-123",
    "user-123",
    UpdateUserObject
        .builder()
        .data(
            UpdateUserRequestDataUnion.user(
                UpdateUserRequestData
                    .builder()
                    .id("1234567890")
                    .attributes(
                        UpdateUserRequestAttributes
                            .builder()
                            .enrolledRewards(
                                Arrays.asList(EnrolledRewardsType.CARDLINKED)
                            )
                            .email("user@example.com")
                            .hashedEmail("a94a8fe5ccb19ba61c4c0873d391e987982fbbd3e2d8a5b76e45a1d4c4e2e3a1")
                            .birthYear("1990")
                            .phoneNumbers(
                                Optional.of(
                                    Arrays.asList(
                                        PhoneNumber
                                            .builder()
                                            .number("+14155552671")
                                            .type(PhoneNumberType.MOBILE)
                                            .build(),
                                        PhoneNumber
                                            .builder()
                                            .number("+12125550188")
                                            .type(PhoneNumberType.HOME)
                                            .build()
                                    )
                                )
                            )
                            .postalCodes(
                                Optional.of(
                                    Arrays.asList(
                                        PostalCode
                                            .builder()
                                            .code("11238")
                                            .type(PostalCodeType.PHYSICAL)
                                            .build(),
                                        PostalCode
                                            .builder()
                                            .code("10028")
                                            .type(PostalCodeType.BILLING)
                                            .build()
                                    )
                                )
                            )
                            .federatedUserId("9876543210")
                            .build()
                    )
                    .build()
            )
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**data:** `UpdateUserRequestDataUnion` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.delete(organizationId, userId) -> DeleteUserResponseObject</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Call this endpoint to delete a specified enrolled user from the rewards program and Kard's system. Users can be re-enrolled into rewards by calling the [Create User](/2024-10-01/api/users/create) endpoint using the same `id` from before.<br/>

<b>Required scopes:</b> `user:delete`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.users().delete("organization-123", "user-123");
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Issuers Attributions
<details><summary><code>client.issuers.attributions.listAttributions(organizationId) -> ListAttributionsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve the attribution events Kard stores for transaction matching, newest `eventDate` first.
These are the activations and impressions that count toward matching, plus every activate and boost
sent through the CTA endpoints. It is not a log of every impression, view or click.

`filter[startDate]` and `filter[endDate]` are required when `filter[userId]` is not provided, with a window of 31 days at most.

<b>Required scopes:</b> `rewards/attributions.read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.issuers().attributions().listAttributions(
    "organization-123",
    ListAttributionsRequest
        .builder()
        .filterEventCode(
            Arrays.asList(EventCode.ACTIVATE)
        )
        .filterUserId("user-123")
        .filterType(AttributionType.OFFER_ATTRIBUTION)
        .filterEntityId("offer-456")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**filterUserId:** `Optional<String>` — Return events for this user only
    
</dd>
</dl>

<dl>
<dd>

**filterType:** `Optional<AttributionType>` — Return events of this attribution type only
    
</dd>
</dl>

<dl>
<dd>

**filterEntityId:** `Optional<String>` — The offer, notification or slot ID, depending on `filter[type]`. To look up an offer, use it with `filter[type]=offerAttribution`.
    
</dd>
</dl>

<dl>
<dd>

**filterEventCode:** `Optional<EventCode>` — Return events with any of these event codes
    
</dd>
</dl>

<dl>
<dd>

**filterMedium:** `Optional<AttributionMedium>` — Return events with any of these mediums
    
</dd>
</dl>

<dl>
<dd>

**filterRank:** `Optional<Integer>` — Match `state.rank`, the offer's position in the list when the event happened. Only events recorded after this endpoint launched carry `state`.
    
</dd>
</dl>

<dl>
<dd>

**filterPlacementId:** `Optional<String>` — Match `state.placementId`. Only events recorded after this endpoint launched carry `state`.
    
</dd>
</dl>

<dl>
<dd>

**filterStartDate:** `Optional<OffsetDateTime>` — Return events with `eventDate` at or after this time (ISO 8601, inclusive)
    
</dd>
</dl>

<dl>
<dd>

**filterEndDate:** `Optional<OffsetDateTime>` — Return events with `eventDate` before this time (ISO 8601, exclusive)
    
</dd>
</dl>

<dl>
<dd>

**pageAfter:** `Optional<String>` — Cursor for forward pagination (next page), taken from `links.next`.
    
</dd>
</dl>

<dl>
<dd>

**pageBefore:** `Optional<String>` — Cursor for backward pagination (previous page), taken from `links.prev`.
    
</dd>
</dl>

<dl>
<dd>

**pageSize:** `Optional<Integer>` — Number of items per page. Defaults to 10 if not specified and maximum value allowed 100 items per page.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Notifications Subscriptions
<details><summary><code>client.notifications.subscriptions.get(organizationId) -> SubscriptionsResponseObject</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Call this endpoint to fetch the subscriptions of the provided issuer.<br/>
<b>Required scopes:</b> `notifications:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.notifications().subscriptions().get(
    "organization-123",
    GetSubscriptionsRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**filterEventName:** `Optional<NotificationType>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.notifications.subscriptions.create(organizationId, request) -> CreateSubscriptionsResponseObject</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Call this endpoint to subscribe to notification events.<br/>
<b>Required scopes:</b> `notifications:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.notifications().subscriptions().create(
    "organization-123",
    SubscriptionRequestBody
        .builder()
        .data(
            Arrays.asList(
                SubscriptionRequestUnion.subscription(
                    SubscriptionRequest
                        .builder()
                        .attributes(
                            SubscriptionRequestAttributes
                                .builder()
                                .eventName(NotificationType.EARNED_REWARD_APPROVED)
                                .webhookUrl("https://webhookUrl.com/post")
                                .enabled(true)
                                .build()
                        )
                        .build()
                )
            )
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**data:** `List<SubscriptionRequestUnion>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.notifications.subscriptions.update(organizationId, subscriptionId, request) -> UpdateSubscriptionsResponseObject</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Call this endpoint to update existing notification subscriptions.<br/>
<b>Required scopes:</b> `notifications:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.notifications().subscriptions().update(
    "organization-123",
    "subscription-123",
    UpdateSubscriptionRequestBody
        .builder()
        .data(
            UpdateSubscriptionRequestUnion.subscription(
                UpdateSubscriptionRequest
                    .builder()
                    .attributes(
                        UpdateSubscriptionRequestAttributes
                            .builder()
                            .eventName(NotificationType.EARNED_REWARD_APPROVED)
                            .webhookUrl("https://webhookUrl.com/post")
                            .enabled(true)
                            .build()
                    )
                    .build()
            )
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**subscriptionId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**data:** `UpdateSubscriptionRequestUnion` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Organizations Children
<details><summary><code>client.organizations.children.list(organizationId) -> ChildOrganizationListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List child organizations belonging to the authenticated issuer
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organizations().children().list(
    "organizationId",
    ListChildrenRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `String` — Unique identifier of the parent organization
    
</dd>
</dl>

<dl>
<dd>

**pageAfter:** `Optional<String>` — Cursor value for the next page of results
    
</dd>
</dl>

<dl>
<dd>

**pageSize:** `Optional<Integer>` — Maximum number of records to return [1 - 200] (default = 200)
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organizations.children.create(organizationId, request) -> ChildOrganizationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a child organization by cloning the parent and overriding specified fields. An 8-digit numeric ID is generated automatically. The name is required, must contain at least two letters or numbers, and may contain only letters, numbers, and spaces.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organizations().children().create(
    "organizationId",
    CreateChildRequestBody
        .builder()
        .data(
            CreateChildRequestData
                .builder()
                .attributes(
                    CreateChildAttributes
                        .builder()
                        .name("name")
                        .build()
                )
                .build()
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `String` — Unique identifier of the parent organization
    
</dd>
</dl>

<dl>
<dd>

**data:** `CreateChildRequestData` — Child organization data for creation
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organizations.children.get(organizationId, childId) -> ChildOrganizationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a specific child organization
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organizations().children().get("organizationId", "childId");
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `String` — Unique identifier of the parent organization
    
</dd>
</dl>

<dl>
<dd>

**childId:** `String` — Unique identifier of the child organization
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organizations.children.delete(organizationId, childId) -> DeleteResourceResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete a child organization
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organizations().children().delete("organizationId", "childId");
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `String` — Unique identifier of the parent organization
    
</dd>
</dl>

<dl>
<dd>

**childId:** `String` — Unique identifier of the child organization
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organizations.children.update(organizationId, childId, request) -> ChildOrganizationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update a child organization. Only the name can be changed.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organizations().children().update(
    "organizationId",
    "childId",
    UpdateChildRequestBody
        .builder()
        .data(
            UpdateChildRequestData
                .builder()
                .attributes(
                    UpdateChildAttributes
                        .builder()
                        .build()
                )
                .build()
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `String` — Unique identifier of the parent organization
    
</dd>
</dl>

<dl>
<dd>

**childId:** `String` — Unique identifier of the child organization
    
</dd>
</dl>

<dl>
<dd>

**data:** `UpdateChildRequestData` — Child organization data for update
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Organizations ContentStrategies
<details><summary><code>client.organizations.contentStrategies.list(organizationId) -> ContentStrategyListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List content strategies belonging to the authenticated organization
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organizations().contentStrategies().list(
    "organizationId",
    ListContentStrategiesRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `String` — Unique identifier of the organization
    
</dd>
</dl>

<dl>
<dd>

**filterName:** `Optional<String>` — Filter by exact content strategy name (unique within an organization)
    
</dd>
</dl>

<dl>
<dd>

**pageAfter:** `Optional<String>` — Cursor value for the next page of results
    
</dd>
</dl>

<dl>
<dd>

**pageSize:** `Optional<Integer>` — Maximum number of records to return [1 - 200] (default = 200)
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organizations.contentStrategies.create(organizationId, request) -> ContentStrategyResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a content strategy for the organization. The strategy name must be unique within the organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organizations().contentStrategies().create(
    "org-123",
    CreateContentStrategyRequestBody
        .builder()
        .data(
            CreateContentStrategyRequestData
                .builder()
                .attributes(
                    CreateContentStrategyAttributes
                        .builder()
                        .name("Featured Travel")
                        .filters(
                            ContentStrategyFilters
                                .builder()
                                .merchants(
                                    Optional.of(
                                        Arrays.asList("merchant-123")
                                    )
                                )
                                .offerFeatures(
                                    Optional.of(
                                        Arrays.asList(OfferFeatures.INTERACTIVE)
                                    )
                                )
                                .build()
                        )
                        .sort(ContentStrategySort.HIGHEST_CASHBACK)
                        .categories(
                            Arrays.asList(CategoryOption.TRAVEL)
                        )
                        .categoryExclusions(
                            Arrays.asList(CategoryOption.GAS)
                        )
                        .merchantExclusions(
                            Arrays.asList("merchant-abc")
                        )
                        .build()
                )
                .build()
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `String` — Unique identifier of the organization
    
</dd>
</dl>

<dl>
<dd>

**data:** `CreateContentStrategyRequestData` — Content strategy data for creation
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organizations.contentStrategies.get(organizationId, contentStrategyId) -> ContentStrategyResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a specific content strategy
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organizations().contentStrategies().get("organizationId", "contentStrategyId");
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `String` — Unique identifier of the organization
    
</dd>
</dl>

<dl>
<dd>

**contentStrategyId:** `String` — Unique identifier of the content strategy (UUID v7)
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organizations.contentStrategies.update(organizationId, contentStrategyId, request) -> ContentStrategyResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Replace a content strategy. All fields must be provided; any omitted attribute is treated as cleared.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organizations().contentStrategies().update(
    "organizationId",
    "contentStrategyId",
    UpdateContentStrategyRequestBody
        .builder()
        .data(
            UpdateContentStrategyRequestData
                .builder()
                .attributes(
                    UpdateContentStrategyAttributes
                        .builder()
                        .name("name")
                        .filters(
                            ContentStrategyFilters
                                .builder()
                                .build()
                        )
                        .categories(
                            Arrays.asList(CategoryOption.ARTS_ENTERTAINMENT)
                        )
                        .categoryExclusions(
                            Arrays.asList(CategoryOption.ARTS_ENTERTAINMENT)
                        )
                        .merchantExclusions(
                            Arrays.asList("merchantExclusions")
                        )
                        .build()
                )
                .build()
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `String` — Unique identifier of the organization
    
</dd>
</dl>

<dl>
<dd>

**contentStrategyId:** `String` — Unique identifier of the content strategy (UUID v7)
    
</dd>
</dl>

<dl>
<dd>

**data:** `UpdateContentStrategyRequestData` — Content strategy data for update
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organizations.contentStrategies.delete(organizationId, contentStrategyId) -> DeleteResourceResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete a content strategy. Returns 409 if the strategy is still referenced by another resource.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organizations().contentStrategies().delete("organizationId", "contentStrategyId");
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `String` — Unique identifier of the organization
    
</dd>
</dl>

<dl>
<dd>

**contentStrategyId:** `String` — Unique identifier of the content strategy (UUID v7)
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Organizations Placements
<details><summary><code>client.organizations.placements.list(organizationId) -> PlacementListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List placements belonging to the authenticated organization
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organizations().placements().list(
    "organizationId",
    ListPlacementsRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `String` — Unique identifier of the organization
    
</dd>
</dl>

<dl>
<dd>

**filterType:** `Optional<PlacementTypeFilter>` — Filter by placement type (placement, placementPushNotification, placementEmail, placementBatchActivation, or placementGroup)
    
</dd>
</dl>

<dl>
<dd>

**filterName:** `Optional<String>` — Filter by exact placement name (unique within an organization per type)
    
</dd>
</dl>

<dl>
<dd>

**filterContentStrategyId:** `Optional<String>` — Filter by the ID of the content strategy linked to the placement
    
</dd>
</dl>

<dl>
<dd>

**include:** `Optional<String>` — CSV list of related resources to embed in the `included` array. Supported paths: `contentStrategy` (the direct content strategy of a non-batch placement), `slots` (the slot resources of a batch-activation or group placement), `slots.placement` (and the placement each slot references), and `slots.placement.contentStrategy` (and the content strategy of each referenced placement). Dotted paths implicitly include all intermediate resources.
    
</dd>
</dl>

<dl>
<dd>

**pageAfter:** `Optional<String>` — Cursor value for the next page of results
    
</dd>
</dl>

<dl>
<dd>

**pageSize:** `Optional<Integer>` — Maximum number of records to return [1 - 200] (default = 200)
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organizations.placements.create(organizationId, request) -> PlacementFormatUnion</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a placement for the organization. Use type "placement" for standard placements (requires name and availableSlots), "placementPushNotification" for push-notification placements (requires name and cadence; availableSlots is automatically set to 1), "placementEmail" for email placements (requires name, cadence, and availableSlots), "placementBatchActivation" for batch-activation placements (requires name, refreshInterval, and slots), or "placementGroup" for group placements (requires name and slots).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organizations().placements().create(
    "org-123",
    CreatePlacementRequestBody
        .builder()
        .data(
            CreatePlacementDataUnion.placement(
                CreateStandardPlacementData
                    .builder()
                    .attributes(
                        CreateStandardAttributes
                            .builder()
                            .name("Homepage Banner")
                            .availableSlots(5)
                            .build()
                    )
                    .build()
            )
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `String` — Unique identifier of the organization
    
</dd>
</dl>

<dl>
<dd>

**data:** `CreatePlacementDataUnion` — Placement data for creation
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organizations.placements.get(organizationId, placementId) -> PlacementResource</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a specific placement
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organizations().placements().get(
    "organizationId",
    "placementId",
    GetPlacementRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `String` — Unique identifier of the organization
    
</dd>
</dl>

<dl>
<dd>

**placementId:** `String` — Unique identifier of the placement (UUID v7)
    
</dd>
</dl>

<dl>
<dd>

**include:** `Optional<String>` — CSV list of related resources to embed in the `included` array. Supported paths: `contentStrategy` (the direct content strategy of a non-batch placement), `slots` (the slot resources of a batch-activation or group placement), `slots.placement` (and the placement each slot references), and `slots.placement.contentStrategy` (and the content strategy of each referenced placement). Dotted paths implicitly include all intermediate resources.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organizations.placements.update(organizationId, placementId, request) -> PlacementFormatUnion</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Replace a placement. All fields must be provided. Use type "placement", "placementPushNotification", "placementEmail", "placementBatchActivation", or "placementGroup" to set the placement kind. If the type is "placementPushNotification", availableSlots is automatically set to 1.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organizations().placements().update(
    "organizationId",
    "placementId",
    UpdatePlacementRequestBody
        .builder()
        .data(
            UpdatePlacementDataUnion.placement(
                UpdateStandardPlacementData
                    .builder()
                    .attributes(
                        UpdateStandardAttributes
                            .builder()
                            .name("name")
                            .availableSlots(1)
                            .build()
                    )
                    .build()
            )
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `String` — Unique identifier of the organization
    
</dd>
</dl>

<dl>
<dd>

**placementId:** `String` — Unique identifier of the placement (UUID v7)
    
</dd>
</dl>

<dl>
<dd>

**data:** `UpdatePlacementDataUnion` — Placement data for update
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organizations.placements.delete(organizationId, placementId) -> DeleteResourceResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete a placement
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organizations().placements().delete("organizationId", "placementId");
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `String` — Unique identifier of the organization
    
</dd>
</dl>

<dl>
<dd>

**placementId:** `String` — Unique identifier of the placement (UUID v7)
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organizations.placements.createOnDemand(organizationId, request) -> OnDemandPlacementResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Fire a one-off ad-hoc push or email notification batch for the organization without a persistent placement. Pin the audience with exactly one of `placementId` or `offerIds` (supplying both or neither is rejected). Rate limited to once per 24 hours per issuer: a request inside the window returns 429 with a `Retry-After` header indicating how many seconds to wait. On success the workflow is triggered and a 202 is returned with the recorded request id.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.organizations().placements().createOnDemand(
    "org-123",
    CreateOnDemandPlacementRequestBody
        .builder()
        .data(
            CreateOnDemandPlacementData
                .builder()
                .type("placementOnDemand")
                .attributes(
                    CreateOnDemandPlacementAttributes
                        .builder()
                        .medium(OnDemandMedium.PUSH)
                        .placementId("01961e5a-b74c-7d42-8456-d3a1f2c90e71")
                        .build()
                )
                .build()
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `String` — Unique identifier of the organization
    
</dd>
</dl>

<dl>
<dd>

**data:** `CreateOnDemandPlacementData` — On-demand placement fire parameters
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Users Attributions
<details><summary><code>client.users.attributions.create(organizationId, userId, request) -> CreateAttributionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Call this endpoint to send attribution events made by a single enrolled user for processing. A maximum of 100 events can be included in a single request.

<b>Required scopes:</b> `attributions:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.users().attributions().create(
    "organization-123",
    "user-123",
    CreateAttributionRequestObject
        .builder()
        .data(
            Arrays.asList(
                CreateAttributionRequestUnion.offerAttribution(
                    OfferAttributionRequest
                        .builder()
                        .attributes(
                            OfferAttributionAttributes
                                .builder()
                                .entityId("60e4ba1da31c5a22a144c075")
                                .eventCode(EventCode.VIEW)
                                .medium(OfferMedium.SEARCH)
                                .eventDate(OffsetDateTime.parse("2025-01-01T00:00:00Z"))
                                .build()
                        )
                        .build()
                ),
                CreateAttributionRequestUnion.offerAttribution(
                    OfferAttributionRequest
                        .builder()
                        .attributes(
                            OfferAttributionAttributes
                                .builder()
                                .entityId("60e4ba1da31c5a22a144c077")
                                .eventCode(EventCode.IMPRESSION)
                                .medium(OfferMedium.EMAIL)
                                .eventDate(OffsetDateTime.parse("2025-01-01T00:00:00Z"))
                                .build()
                        )
                        .build()
                ),
                CreateAttributionRequestUnion.offerAttribution(
                    OfferAttributionRequest
                        .builder()
                        .attributes(
                            OfferAttributionAttributes
                                .builder()
                                .entityId("60e4ba1da31c5a22a144c078")
                                .eventCode(EventCode.IMPRESSION)
                                .medium(OfferMedium.PRE_LOGIN)
                                .eventDate(OffsetDateTime.parse("2025-01-01T00:00:00Z"))
                                .state(
                                    AttributionState
                                        .builder()
                                        .source("rewards-landing-page")
                                        .channel("mobile-app")
                                        .build()
                                )
                                .build()
                        )
                        .build()
                ),
                CreateAttributionRequestUnion.notificationAttribution(
                    NotificationAttributionRequest
                        .builder()
                        .attributes(
                            NotificationAttributionAttributes
                                .builder()
                                .entityId("60e4ba1da31c5a22a144c076")
                                .eventCode(EventCode.IMPRESSION)
                                .medium(NotificationMedium.PUSH)
                                .eventDate(OffsetDateTime.parse("2025-01-01T00:00:00Z"))
                                .build()
                        )
                        .build()
                )
            )
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**data:** `List<CreateAttributionRequestUnion>` 

Discriminated union representing the request body for submitting attribution events.
Use `type` to distinguish between the two:
- `offerAttribution`: Events related to viewing or interacting with an offer.
- `notificationAttribution`: Events related to viewing or interacting with a notification.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.attributions.activate(organizationId, userId, offerId) -> ActivateOfferResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Record when a user activates an offer. Creates an attribution event with eventCode=ACTIVATE and medium=CTA.
Optionally include the offer data by passing `include=offer`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.users().attributions().activate(
    "organization-123",
    "user-123",
    "offer-456",
    ActivateOfferRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**offerId:** `String` — The unique identifier of the offer being activated
    
</dd>
</dl>

<dl>
<dd>

**supportedComponents:** `Optional<ComponentType>` — UI component types to include in the offer response (when include=offer).
    
</dd>
</dl>

<dl>
<dd>

**include:** `Optional<ActivateOfferIncludeOption>` — Related resources to include in the response. Allowed value is `offer`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.attributions.boost(organizationId, userId, offerId) -> BoostOfferResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Record when a user boosts an offer. Creates an attribution event with eventCode=BOOST and medium=CTA.
Optionally include the offer data by passing `include=offer`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.users().attributions().boost(
    "organization-123",
    "user-123",
    "offer-456",
    BoostOfferRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**offerId:** `String` — The unique identifier of the offer being boosted
    
</dd>
</dl>

<dl>
<dd>

**supportedComponents:** `Optional<ComponentType>` — UI component types to include in the offer response (when include=offer).
    
</dd>
</dl>

<dl>
<dd>

**include:** `Optional<BoostOfferIncludeOption>` — Related resources to include in the response. Allowed value is `offer`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.attributions.activatePlacementSlot(organizationId, userId, placementId, slotId) -> ActivatePlacementSlotResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Record when a user activates a batch-activation placement slot. Writes a slot-level
`placementSlotAttribution` ACTIVATE event and fans out a per-offer
`offerAttribution` ACTIVATE event for every offer resolved by the slot's content
strategy. The slot-level event id and the resolved `offerIds` are returned so the
partner can render the batch immediately without an extra round-trip to re-fetch
the placement content.

<b>Required scopes:</b> `attributions:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.users().attributions().activatePlacementSlot("organization-123", "user-123", "018f8d6b-1abc-7def-9012-345678901234", "slot-a");
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**placementId:** `String` — Unique identifier of the placement (UUID v7)
    
</dd>
</dl>

<dl>
<dd>

**slotId:** `String` — Stable identifier for the slot within the placement
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Users Auth
<details><summary><code>client.users.auth.getWebViewToken(organizationId, userId) -> WebViewTokenResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves an OAuth token for webview authentication.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.users().auth().getWebViewToken("organization-123", "user-123");
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Users Rewards
<details><summary><code>client.users.rewards.offers(organizationId, userId) -> OffersResponseObject</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve national brand offers that a specified user is eligible for. Call this endpoint to build out your
[targeted offers UX experience](/2024-10-01/api/getting-started#b-discover-a-lapsed-customer-clo). Local offers details
can be found by calling the [Get Eligible Locations](/2024-10-01/api/rewards/locations).<br/>
<b>Required scopes:</b> `rewards:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.users().rewards().offers(
    "organization-123",
    "user-123",
    GetOffersByUserRequest
        .builder()
        .sort(
            Arrays.asList(OfferSortOptions.START_DATE_DESC)
        )
        .pageSize(1)
        .filterIsTargeted(true)
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**pageSize:** `Optional<Integer>` 
    
</dd>
</dl>

<dl>
<dd>

**pageAfter:** `Optional<String>` 
    
</dd>
</dl>

<dl>
<dd>

**pageBefore:** `Optional<String>` 
    
</dd>
</dl>

<dl>
<dd>

**filterSearch:** `Optional<String>` — Case-insensitive substring search. Returns offers whose offer name or category name contains the search string.
    
</dd>
</dl>

<dl>
<dd>

**filterPurchaseChannel:** `Optional<PurchaseChannel>` 
    
</dd>
</dl>

<dl>
<dd>

**filterCategory:** `Optional<CategoryOption>` 
    
</dd>
</dl>

<dl>
<dd>

**filterIsTargeted:** `Optional<Boolean>` 
    
</dd>
</dl>

<dl>
<dd>

**filterHasInteracted:** `Optional<Boolean>` 

Deprecated: use `filter[canRedeem]`, which also returns offers that do not require attribution and gives display-always offers no priority. This filter keeps working.
When `true`, returns only offers the user has interacted with. First come offers that require an `ACTIVATE` attribution event and that the user has activated. Then come offers that require attribution with only an `IMPRESSION` event: viewing them through this endpoint logs that impression, so they need no prior event. When `false` or omitted, no interaction filter applies.
    
</dd>
</dl>

<dl>
<dd>

**filterCanRedeem:** `Optional<Boolean>` — When `true`, returns the kinds of offers `filter[hasInteracted]=true` returns, plus offers that do not require attribution, including offers that only use optional events such as `BOOST`. Offers that require an `ACTIVATE` event the user has activated come first. Unlike `filter[hasInteracted]`, display-always offers get no priority, so one can be left out when another offer takes its merchant channel slot. When both filters are `true`, `filter[hasInteracted]` applies. When `false` or omitted, no redeemability filter applies.
    
</dd>
</dl>

<dl>
<dd>

**sort:** `Optional<OfferSortOptions>` — If provided, response will be sorted by the specified fields
    
</dd>
</dl>

<dl>
<dd>

**include:** `Optional<String>` — CSV list of included resources in the response (e.g "categories"). Allowed value is `categories`.
    
</dd>
</dl>

<dl>
<dd>

**supportedComponents:** `Optional<ComponentType>` — UI component types to include in the response.
    
</dd>
</dl>

<dl>
<dd>

**includeWebViewLinks:** `Optional<Boolean>` — When `true`, each `standardOffer` resource carries a `links.details` URL that opens that offer's details page in the Kard WebView, already authenticated for the user. Append `&source=EMAIL` (or another channel) to attribute the visit. The URL embeds a long-lived user token, so treat it as a credential: place it only in messages sent to that user.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.rewards.placementContent(organizationId, userId, placementId) -> PlacementContentResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve the content for a placement. The placement type is resolved
server-side so callers no longer pick an endpoint by placement type.
Returns a JSON:API document whose `data` resources are self-describing
by `type`: a standard placement returns `standardOffer` resources (with
`links`, optional `included` categories, and `meta`); a batch-activation
or group placement returns `placementBatch` slot resources. Distinguish
the two by each resource's `type`. Email and push-notification
placements also return `standardOffer` resources, as a preview of a
send: up to `availableSlots` offers for email and up to one offer for push.<br/>
<b>Required scopes:</b> `rewards:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.users().rewards().placementContent(
    "organization-123",
    "user-123",
    "placement-homepage-banner",
    GetPlacementContentRequest
        .builder()
        .include(
            Arrays.asList("categories")
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**placementId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**include:** `Optional<String>` — CSV list of included resources in the response (e.g "categories"). Allowed value is `categories`. Only applies to standard placements (those returning `standardOffer` resources).
    
</dd>
</dl>

<dl>
<dd>

**supportedComponents:** `Optional<ComponentType>` — UI component types to include in the response.
    
</dd>
</dl>

<dl>
<dd>

**includeWebViewLinks:** `Optional<Boolean>` — When `true`, each `standardOffer` resource carries a `links.details` URL that opens that offer's details page in the Kard WebView, already authenticated for the user. This covers offers in `data` for standard, email, and push placements, and offers inside each `placementBatch` slot. Append `&source=EMAIL` (or another channel) to attribute the visit. The URL embeds a long-lived user token, so treat it as a credential: place it only in messages sent to that user.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.rewards.locations(organizationId, userId) -> LocationsResponseObject</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve national and local geographic locations that a specified user has eligible in-store offers at. Use this endpoint to build
out your [map-specific UX experiences](/2024-10-01/api/getting-started#c-discover-clos-near-you-map-view).<br/>
<br/>
<b>Required scopes:</b> `rewards:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.users().rewards().locations(
    "organization-123",
    "user-123",
    GetLocationsByUserRequest
        .builder()
        .include(
            Arrays.asList("offers,categories")
        )
        .pageSize(1)
        .filterLatitude(39.9419429)
        .filterLongitude(-75.1446869)
        .filterRadius(10)
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**pageSize:** `Optional<Integer>` 
    
</dd>
</dl>

<dl>
<dd>

**pageAfter:** `Optional<String>` 
    
</dd>
</dl>

<dl>
<dd>

**pageBefore:** `Optional<String>` 
    
</dd>
</dl>

<dl>
<dd>

**filterName:** `Optional<String>` 
    
</dd>
</dl>

<dl>
<dd>

**filterCity:** `Optional<String>` — Case-insensitive substring match on the location's city. Never defines the search area; applied as an additional constraint alongside a radius search when `filter[latitude]`/`filter[longitude]`/`filter[radius]` are also provided.
    
</dd>
</dl>

<dl>
<dd>

**filterZipCode:** `Optional<String>` — Exact-match filter on the location's zip code. Never defines the search area; applied as an additional constraint alongside a radius search when `filter[latitude]`/`filter[longitude]`/`filter[radius]` are also provided.
    
</dd>
</dl>

<dl>
<dd>

**filterState:** `Optional<State>` — Exact-match filter on the location's state. Never defines the search area; applied as an additional constraint alongside a radius search when `filter[latitude]`/`filter[longitude]`/`filter[radius]` are also provided.
    
</dd>
</dl>

<dl>
<dd>

**filterCategory:** `Optional<CategoryOption>` 
    
</dd>
</dl>

<dl>
<dd>

**filterLongitude:** `Optional<Double>` — Longitude of the point to search around. Must be provided together with `filter[latitude]`; combine with `filter[radius]` to run a radius search.
    
</dd>
</dl>

<dl>
<dd>

**filterLatitude:** `Optional<Double>` — Latitude of the point to search around. Must be provided together with `filter[longitude]`; combine with `filter[radius]` to run a radius search.
    
</dd>
</dl>

<dl>
<dd>

**filterRadius:** `Optional<Integer>` — Radius in miles to search around the point given by `filter[latitude]`/`filter[longitude]` (default 10, minimum 1). Has no effect unless both latitude and longitude are also provided — it is ignored when only `filter[zipCode]`, `filter[city]`, or `filter[state]` is used, without lat/long.
    
</dd>
</dl>

<dl>
<dd>

**sort:** `Optional<LocationSortOptions>` — If provided, response will be sorted by the specified fields. Defaults to newest first, equivalent to descending `createdDate`; when `filter[latitude]`/`filter[longitude]` are provided, locations are ordered by ascending distance from that point first, then newest first.
    
</dd>
</dl>

<dl>
<dd>

**include:** `Optional<String>` — CSV list of included resources in the response (e.g "offers,categories"). Allowed values are `offers` and `categories`.
    
</dd>
</dl>

<dl>
<dd>

**supportedComponents:** `Optional<ComponentType>` — UI component types to include in included offers.
    
</dd>
</dl>

<dl>
<dd>

**includeWebViewLinks:** `Optional<Boolean>` — When `true`, each included `standardOffer` resource carries a `links.details` URL that opens that offer's details page in the Kard WebView, already authenticated for the user. Requires `include=offers`. Append `&source=EMAIL` (or another channel) to attribute the visit. The URL embeds a long-lived user token, so treat it as a credential: place it only in messages sent to that user.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

