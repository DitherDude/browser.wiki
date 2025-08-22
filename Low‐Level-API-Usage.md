> [!NOTE]
> This section contains information on how all crates in this repo work at the network level, allowing for recreation and modification without the requirement for understanding the Rust code included. This section is recommended for **technologically advanced users**.

> [!CAUTION]
> Where this section says 'packet', it is **NOT** referring to a standard TCP packet. While this repo _does_ use TCP, it uses a special header value unique to all [DitherDude](https://github.com/DitherDude) networking projects. See [[How to Write a Packet|Universal-Information#how-to-write-a-packet]] before blindly attempting to implement the below functionality.
> 
> Additionally, where this section mentions usage of status/error codes, this refers to a custom implementation of HTTP status codes. This means status codes used may have a slightly different implication to standard HTTP status codes, or include non-standard status codes. See [[Status Codes|Universal-Information#status-codes]] for a comprehensive list of how to map status codes to u32 byte chunks, and [[Sending Error Codes|Universal-Information#sending-error-codes]] when a fatal error is to be reported to the client.
# Server
> [!WARNING]
> This is _not_ the guide for how to host a website, but rather how to construct the server framework. See Hosting a Website (will link) if you wish to build a website instead.
## On Connection
The client will initiate a connection with the server with a data packet of size 14 bytes or greater. If the data is too short, the server responds with a `TOO_SMALL` error code. The data received is to be chunked accordingly:
| Bytes start | Bytes stop | Data type | Usage |
|:-----------:|:----------:|:---------:|-------|
|`0`|`3`|`u32`|Client version major (e.g. the 3 in `3.7.2`)|
|`4`|`7`|`u32`|Client version minor (e.g. the 7 in `3.7.2`)|
|`8`|`11`|`u32`|Client version patch ("tiny") (e.g. the 2 in `3.7.2`)|

This version is then compared against `server`'s version. See [[Compatibility|Universal-Information#compatibility]] to determinine if either:
- The client's version is too new for `server` and is not compatible => return error code `DOWNGRADE_REQUIRED`.
- The client's version it too old for `server` and is not compatible => return error code `UPGRADE_REQUIRED`.

`data` is now set to bytes `12` and onward.
> [!NOTE]
> As of version 0.1.1, the server checks if the data is empty here. I have no idea why I implemented this, as we confirmed earlier that the data is at least `13b`, meaning that there would be at least `1b` of data after trimming, and therefore this check will never run.

| Bytes start | Bytes stop | Data type | Usage |
|:-----------:|:----------:|:---------:|-------|
|`0`|`{x ∈ Z⁺ ∣ x≡0 (mod 5)}`|`UTF-8`|Stacks supported by client. Grouped as char sets of `5b`, and terminated by a `/` byte.|
|`x+1`|`x+1`|`Byte` => `0x2F`|Terminator of stacks field. Indicates the start of the request location.|
|`x+2`|`EOF`|`String`|The location which the user requests to access.|

The following is looped until the `0x2F` character is reached:
1) `server` checks if data length is less than 5. If so, return error `TOO_SMALL`
2) Five bytes are popped off the front of data, and appended to an array of `[u8; 5]` (array of unknown quantity of array of type `Byte` grouped in sets of 5).
3) If data is empty, return error `UNPROCESSABLE`.
4) If `data[0]` (the first `Byte` of data) is `0x2F` (the `/` character), exit the loop.

> [!TIP]
> As there are 256 `UTF-8` characters, and the only limitation is that a stack name cannot start with a `/` character, this means that there is a total of `255*(256^4)=1,095,216,660,480` possible stacks that could be implemented!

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
> While I have a space between the stacks and the protocol, this is not needed, as the first `5b` represent the stack, and the protocol is whitespace trimmed. This means that the first line could also read `MRKDNindex.md` or `MRKDN    index.md`.

### Relative protocol
```console
MRKDN index.md
```
This is the most common protocol. This indicates that the following should be appended to the end of the request; i.e.
- Client requests endpoint `/` => file at `/path/to/website/index.md` is returned.
- Client requests endpoint `/page` => file at `/path/to/website/page/index.md` is returned.
- Client requests endpoint `////////account/login//////` => file at `/path/to/website/account/login/index.md` is returned.

If the requested file does not exist, `server` returns error `NOT_FOUND`.
If the requested file exists but `server` cannot access it (e.g. missing required permissions), returns error `NOT_FOUND`. I don't know why it does this, in a future commit I may change this to error code `FORBIDDEN`.

### Definite protocol
```console
HTMLX /index.htmx
```
This protocol will _always_ point to the same file, regardless of the endpoint; i.e.
- Client requests endpoint `/` => file at `/path/to/website/index.htmx` is returned.
- Client requests endpoint `/page` => file at `/path/to/website/index.htmx` is returned.
- Client requests endpoint `////////account/login//////` => file at `/path/to/website/index.htmx` is returned.

If the file at `/path/to/website/index.htmx` doesn't exist, error code `SHAT_THE_BED` is returned, as this is the result of a server-side misconfiguration.


### Wildcard protocol
```console
RWDTA
```
This protocol points to the file specified by the user's endpoint; i.e.
- Client requests endpoint `/` => return error `NOT_FOUND` (as no file can exist with no name).
- Client requests endpoint `/page` => file at `/path/to/website/page` is returned.
- Client requests endpoint `/forbidden/logs/credit_cards.csv` => file at `/path/to/website/forbidden/logs/credit_cards.csv` is returned.

> [!NOTE]
> The Wildcard protocol uses the exact same method as the Define protocol; i.e. the returned file is `{endpoint}/{protocol}`. This means that technically requesting Wildcard `/page` will request `/page/`. However, the `pathcheck()` function (which determines if the path is safe to access; e.g. `/../../passwords.txt` should in theory point to `/path/passwords.txt`, but this is caught and blocked) will trim the excess `/` at the end when creating the path buffer, returning file `/path/to/website/page`.
If the requested file doesn't exist, error code `NOT_FOUND` is returned.
## Returning the File
If a file is to be returned to the client, the return packet is structured as so:

| Bytes start | Bytes stop | Data type | Usage |
|:-----------:|:----------:|:---------:|-------|
|`0`|`3`|`Byte` => `0xC8000000`|Success status code|
|`4`|`8`|`String`|Stack server used. As `server` might not use the first stack the user requested, `server` reports to the client which stack was used|
|`9`|`EOF`|`String`|Content of file to be returned to the client.|

A sample response could look like this:
```console
\xC8\x00\x00\x00\x4D\x52\x4B\x44\x4E\x23\x20\x48\x65\x6C\x6C\x6F\x2C\x20\x57\x6F\x72\x6C\x64\x21
```
which translates to:
- `server` responds to request with staus code `SUCCESS`.
- `server` resolved to stack `MRKDN`.
- `server` sent file payload of `# Hello, World!` to client.

The connection to the client is now dropped silently, and the connection handshake is over.

## DNS Provider
> [!CAUTION]
> The code of version `0.1.1` is completely fucked up. While I will fix it in a future commit, for now I will preempt each erroneous section of the API with a CAUTION box like this.

## On Connection
The client will initiate a connection with the server with a data packet of size 14 bytes or greater. If the data is too short, the server responds with a `TOO_SMALL` error code. The data received is to be chunked accordingly:
| Bytes start | Bytes stop | Data type | Usage |
|:-----------:|:----------:|:---------:|-------|
|`0`|`3`|`u32`|Client version major (e.g. the 3 in `3.7.2`)|
|`4`|`7`|`u32`|Client version minor (e.g. the 7 in `3.7.2`)|
|`8`|`11`|`u32`|Client version patch ("tiny") (e.g. the 2 in `3.7.2`)|

This version is then compared against `server`'s version. See [[Compatibility|Universal-Information#compatibility]] to determinine if either:
- The client's version is too new for `server` and is not compatible => return error code `DOWNGRADE_REQUIRED`.
- The client's version it too old for `server` and is not compatible => return error code `UPGRADE_REQUIRED`.
> [!CAUTION]
> `is_last_block` is likely supposed to be byte `12`. I will confirm this when I write the Backend page.

`data` is set to bytes `13` and onward, and `is_last_block` (Bool) is set to byte `13`
| Bytes start | Bytes stop | Data type | Usage |
|:-----------:|:----------:|:---------:|-------|
|`12`|`12`|`Garbage`|`{UNUSED}. Likely supposed to be the value for `is_last_block`.|
|`13`|`13`|`Bool`|`is_last_block`. Note how this is _also_ the first byte of `data`.|
|`13`|`EOF`|`String`|`data`; The block in a DNS chain that the user is requesting.|

### `is_last_block: Bool`
> [!NOTE]
> For this example, assume the user requests to resolve `my.site.com`. To prevent confusion with future websites, I will use local `192.168.0.XXX` IPs as the "resolved" addresses. 