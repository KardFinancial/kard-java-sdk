# Kard Java Library

[![fern shield](https://img.shields.io/badge/%F0%9F%8C%BF-Built%20with%20Fern-brightgreen)](https://buildwithfern.com?utm_source=github&utm_medium=github&utm_campaign=readme&utm_source=Kard%2FJava)
[![Maven Central](https://img.shields.io/maven-central/v/com.getkard/kard-financial-sdk)](https://central.sonatype.com/artifact/com.getkard/kard-financial-sdk)

The Kard Java library provides convenient access to the Kard APIs from Java.

## Table of Contents

- [Installation](#installation)
- [Reference](#reference)
- [Usage](#usage)
- [Environments](#environments)
- [Base Url](#base-url)
- [Exception Handling](#exception-handling)
- [Authentication](#authentication)
- [Advanced](#advanced)
  - [Custom Client](#custom-client)
  - [Retries](#retries)
  - [Timeouts](#timeouts)
  - [Custom Headers](#custom-headers)
  - [Access Raw Response Data](#access-raw-response-data)
- [Contributing](#contributing)

## Installation

### Gradle

Add the dependency in your `build.gradle` file:

```groovy
dependencies {
  implementation 'com.getkard:kard-financial-sdk:32.0.2'
}
```

### Maven

Add the dependency in your `pom.xml` file:

```xml
<dependency>
  <groupId>com.getkard</groupId>
  <artifactId>kard-financial-sdk</artifactId>
  <version>32.0.2</version>
</dependency>
```

## Reference

A full reference for this library is available [here](./reference.md).

## Usage

Instantiate and use the client with the following:

```java
package com.example.usage;

import com.kard.api.KardApiClient;
import com.kard.api.resources.commons.types.EnrolledRewardsType;
import com.kard.api.resources.users.types.CreateUsersObject;
import com.kard.api.resources.users.types.PhoneNumber;
import com.kard.api.resources.users.types.PhoneNumberType;
import com.kard.api.resources.users.types.PostalCode;
import com.kard.api.resources.users.types.PostalCodeType;
import com.kard.api.resources.users.types.UserRequestAttributes;
import com.kard.api.resources.users.types.UserRequestData;
import com.kard.api.resources.users.types.UserRequestDataUnion;
import java.util.Arrays;
import java.util.Optional;

public class Example {
    public static void main(String[] args) {
        KardApiClient client = KardApiClient.withCredentials("<clientId>", "<clientSecret>")
            .build()
        ;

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
    }
}
```

## Environments

This SDK allows you to configure different environments for API requests.

```java
import com.kard.api.KardApiClient;
import com.kard.api.core.Environment;

KardApiClient client = KardApiClient
    .builder()
    .environment(Environment.Production)
    .build();
```

## Base Url

You can set a custom base URL when constructing the client.

```java
import com.kard.api.KardApiClient;

KardApiClient client = KardApiClient
    .builder()
    .url("https://example.com")
    .build();
```

## Exception Handling

When the API returns a non-success status code (4xx or 5xx response), an API exception will be thrown.

```java
import com.kard.api.core.KardApiApiException;

try{
    client.users().create(...);
} catch (KardApiApiException e){
    // Do something with the API exception...
}
```

## Authentication

This SDK supports two authentication methods:

### Option 1: Direct Bearer Token

If you already have a valid access token, you can use it directly:

```java
KardApiClient client = KardApiClient.builder()
    .token("your-access-token")
    .url("https://api.example.com")
    .build();
```

### Option 2: OAuth Client Credentials

The SDK can automatically handle token acquisition and refresh:

```java
KardApiClient client = KardApiClient.builder()
    .credentials("client-id", "client-secret")
    .url("https://api.example.com")
    .build();
```

## Advanced

### Custom Client

This SDK is built to work with any instance of `OkHttpClient`. By default, if no client is provided, the SDK will construct one.
However, you can pass your own client like so:

```java
import com.kard.api.KardApiClient;
import okhttp3.OkHttpClient;

OkHttpClient customClient = ...;

KardApiClient client = KardApiClient
    .builder()
    .httpClient(customClient)
    .build();
```

### Retries

The SDK is instrumented with automatic retries with exponential backoff. A request will be retried as long
as the request is deemed retryable and the number of retry attempts has not grown larger than the configured
retry limit (default: 2). Before defaulting to exponential backoff, the SDK will first attempt to respect
the `Retry-After` header (as either in seconds or as an HTTP date), and then the `X-RateLimit-Reset` header
(as a Unix timestamp in epoch seconds); failing both of those, it will fall back to exponential backoff.

A request is deemed retryable when any of the following HTTP status codes is returned:

- [408](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/408) (Timeout)
- [429](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/429) (Too Many Requests)
- [5XX](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/500) (Internal Server Errors)

Use the `maxRetries` client option to configure this behavior.

```java
import com.kard.api.KardApiClient;

KardApiClient client = KardApiClient
    .builder()
    .maxRetries(1)
    .build();
```

### Timeouts

The SDK defaults to a 60 second timeout. You can configure this with a timeout option at the client or request level.
```java
import com.kard.api.KardApiClient;
import com.kard.api.core.RequestOptions;

// Client level
KardApiClient client = KardApiClient
    .builder()
    .timeout(60)
    .build();

// Request level
client.users().create(
    ...,
    RequestOptions
        .builder()
        .timeout(60)
        .build()
);
```

### Custom Headers

The SDK allows you to add custom headers to requests. You can configure headers at the client level or at the request level.

```java
import com.kard.api.KardApiClient;
import com.kard.api.core.RequestOptions;

// Client level
KardApiClient client = KardApiClient
    .builder()
    .addHeader("X-Custom-Header", "custom-value")
    .addHeader("X-Request-Id", "abc-123")
    .build();
;

// Request level
client.users().create(
    ...,
    RequestOptions
        .builder()
        .addHeader("X-Request-Header", "request-value")
        .build()
);
```

### Access Raw Response Data

The SDK provides access to raw response data, including headers, through the `withRawResponse()` method.
The `withRawResponse()` method returns a raw client that wraps all responses with `body()` and `headers()` methods.
(A normal client's `response` is identical to a raw client's `response.body()`.)

```java
KardApiHttpResponse response = client.users().withRawResponse().create(...);

System.out.println(response.body());
System.out.println(response.headers().get("X-My-Header"));
```

## Contributing

While we value open-source contributions to this SDK, this library is generated programmatically.
Additions made directly to this library would have to be moved over to our generation code,
otherwise they would be overwritten upon the next generated release. Feel free to open a PR as
a proof of concept, but know that we will not be able to merge it as-is. We suggest opening
an issue first to discuss with us!

On the other hand, contributions to the README are always very welcome!
