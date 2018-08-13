## ICS parser for erlang
### 1. RFCs, CalDav and ICS

* The RFCs are mainly used to develop a "standard" network protocol, a function of a network protocol or any feature which is related with network communication.

* CalDav is the protocol for any calendar application, and ICS is the format in which the calendar data is stored, and the RFC description of the ICS files is the RFC5545

### 2. Generating the parser

* Every RFC description has an ABNF file which contains only the rules specified in the RFC

* Use [this generator](https://github.com/tortelio/abnfc) to create the parser for the ICS files,
this can create an erlang parser for any ABNF, by running the `abnfc:file/1` function on the ABNF file
or using the `abnfc` escript located in the `priv/` folder

### 3. Modifications

* However the generated parser is not completely perfect.

* The rfc5545.abnf did not contained some of the functions that it uses, so we need
to generate parsers for other RFC descriptions which has those functions

* These RFC descriptions can be found in the `priv/abnf` folder

* Create .hrl files for the parsers and include the functions they need from the others,
[like you can see here](https://github.com/tortelio/eics/tree/parser/include)

* The last problem is that the parser does not recognize UTF-8 characters,
in order to solve this only two modification is needed:

In rfc3629.erl modify function `UTF8-tail/0` (in line 97) to allow chars up to 400:
```erlang
fun ([C | Tl]) when (C >= 128) and (C =< 400) ->
```
In rfc5545.erl modify function `NON-US-ASCII/0` (in line 433) to check `UTF8-tail/0`
```erlang
'__alt'(['UTF8-2'(), 'UTF8-3'(), 'UTF8-tail'()]).
```
### 4. Usage notes

* One important part of the RFC5545 description is this
```
Lines of text SHOULD NOT be longer than 75 octets, excluding the line break.
Long content lines SHOULD be split into a multiple line representations using
a line "folding" technique. That is, a long line can be split between any two
characters by inserting a CRLF immediately followed by a single linear
white-space character (i.e.,SPACE or HTAB).
example:
DESCRIPTION:This is a lo
 ng description
  that exists on a long line.
```
However the parser can not process these folded lines, it can only handle a full line of ICS data, so first we have to unfold these lines with the `unfold/1` function.

## 5. Parsing an ICS file

Each line is a component of the ICS. To parse a line we need to create an atom from the component name (it's the second element of the tuple which is returned by calling `rfc5545:decode/2` with 'component'), then call `rfc5545:decode/2` with that atom as the first argument. After this you get a parsed line in a list of lists.

**Note:** Every line has to have a "\r\n" at the end when using `rfc5545:decode/2`