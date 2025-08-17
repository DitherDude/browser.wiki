> [!NOTE]
> This section contains information on how all crates in this repo work at the network level, allowing for recreation and modification without the requirement for understanding the Rust code included. This section is recommended for **technologically advanced users**.

> [!CAUTION]
> Where this section says 'packet', it is **NOT** referring to a standard TCP packet. While this repo _does_ use TCP, it uses a special header value unique to all [DitherDude](https://github.com/DitherDude) networking projects. See How to Write a Packet (will link) before blindly attempting to implement the below functionality.
> 
> Additionally, where this section mentions usage of status/error codes, this refers to a custom implementation of HTTP status codes. This means status codes used may have a slightly different implication to standard HTTP status codes, or include non-standard status codes. See Status Codes (will link) for a comprehensive list of how to map status codes to u32 byte chunks, and Sending Error Codes (will link) when a fatal error is to be reported to the client.
# Server
> [!WARNING]
> This is _not_ the guide for how to host a website, but rather how to construct the server framework. See Hosting a Website (will link) if you wish to build a website instead.
## On Connection
The client will initiate a connection with the server with a data packet of size 14 bytes or greater. If the data is too short, the server responds with a `TOO_SMALL` error code. The data received it to be chunked accordingly:
| Bytes start | Bytes stop | Data type | Usage |
|:-----------:|:----------:|:---------:|-------|
|`0`|`3`|`u32`|Client version major (e.g. the 3 in `3.7.2`)|
|`4`|`7`|`u32`|Client version minor (e.g. the 7 in `3.7.2`)|
|`8`|`11`|`u32`|Client version patch ("tiny") (e.g. the 2 in `3.7.2`)|
This version is then compared against `server`'s version. See Compatibility (will link) to determinine if either:
- The client's version is too new for `server` and is not compatible => return error code `DOWNGRADE_REQUIRED`.
- The client's version it too old for `server` and is not compatible => return error code `UPGRADE_REQUIRED`.
We now only focus on bytes `12` and onward.
> [!NOTE]
> As of version 0.1.1, the server checks if the data is empty here. I have no idea why I implemented this, as we confirmed earlier that the data is at least `13b`, meaning that there would be at least `1b` of data after trimming, and by extension this check will never run.

| Bytes start | Bytes stop | Data type | Usage |
|:-----------:|:----------:|:---------:|-------|
|`0`|{x∈Z<sup>+</sup> ∣ x≡0(mod5)}|`UTF-8`|Stacks supported by client. Grouped as char sets of `5b`, and terminated by a `/` byte.|
|`x+1`|`x+1`|`Byte` => `0x2F`|Terminator of stacks field. Indicates the start of the request location.|
|`x+2`|`EOF`|`String`|The location which the user requests to access.|

The following is looped until the `0x2F` character is reached:
1) `server` checks if data length is less than 5. If so, return error `TOO_SMALL`
2) Five bytes are popped off the front of data, and appended to an array of `[u8; 5]` (array of unknown quantity of array of type `Byte` grouped in sets of 5).
3) If data is empty, return error `UNPROCESSABLE`.
4) If `data[0]` (the first `Byte` of data) is `0x2F` (the `/` character), exit the loop.

A sample packet could look like this:
```console
\x00\x00\x00\x00\x01\x00\x00\x00\x01\x00\x00\x00\x4D\x52\x4B\x44\x4E\x48\x54\x4D\x4C\x58\x2F\x70\x61\x67\x65
```
which translates to:
- Client is using version `0.1.1`
- Client supports protocols `MRKDN` and `HTMLX`. As `MRKDN` is before `HTMLX`, `MRKDN` is preferred over `HTMLX`.
- Client would like to access endpoint `/page`.

`server` then loops through each client protocol, first to last. If the server supports the stack specified by the client (see [Creating a stacks.txt File](#creating-a-stackstxt-file)), the stack is selected, and the loop is exited.
If no stack could be selected, return error `UNPROCESSABLE`.

## Creating a stacks.txt File
This is the file used by `server` to define how stacks are to be parsed. There are three different types of stack protocols: Relative, Definite, and Wildcard. The following example showcases the usage of all three types of protcols, and will be used for the explanation of each protocol below. For this example, assume your website is hosted on `/path/to/website`.

```console
user@linux:/path/to/website$ cat stacks.txt
MRKDN index.md
HTMLX /index.htmx
RWDTA
user@linux:/path/to/website$
```

> [!TIP]
> while I have a space between the stacks and the protocol, this is not needed, as the first `5b` represent the stack, and the protocol is whitespace trimmed. This means that the first line could also read `MRKDNindex.md` or `MRKDN    index.md`.

### Relative protocol
```console
MRKDN index.md
```
This is the most common protocol. This indicates that the following should be appended to the end of the request; i.e.
- Client requests endpoing `/` => file at `/path/to/website/index.md` is returned.
- Client requests endpoint `/page` => file at `/path/to/website/page/index.md` is returned.
- Client requests endpoint `////////account/login//////` => file at `/path/to/website/account/login/index.md` is returned.

If the requested file does not exist, `server` returns error `NOT_FOUND`.
If the requested file exists but `server` cannot access it (e.g. missing required permissions), returns error `NOT_FOUND`. I don't know why it does this, in a future commit I will change this to error code `FORBIDDEN`.

### Definite protocol
```console
HTMLX /index.htmx
```
This protocol will _always_ point to the same file, regardless of the endpoint; i.e.
- Client requests endpoint `/` => file at `/path/to/website/index.htmx` is returned.
- Client requests endpoint `/` => file at `/path/to/website/index.htmx` is returned.