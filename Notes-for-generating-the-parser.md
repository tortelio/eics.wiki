## ICS parser for erlang
### 1. RFCs, CalDav and ICS

* The RFCs are mainly used to develop a "standard" network protocol, a function of a network protocol or any feature which is related with network communication.

* CalDav is the protocol for any calendar application, and ICS is the format in which the calendar data is stored, and the RFC description of the ICS files is the RFC5545

### 2. Generating the parser

* Every RFC description has an ABNF file which contains only the rules specified in the RFC

* Use [this generator](https://github.com/tortelio/abnfc) to create our parser for the ICS files, this can create an erlang parser for any ABNF

### 3. Modifications

* However the generated parser is not completely perfect.

* The rfc5545.abnf did not contained some of the functions that it uses, so we need to generate parsers for other RFC descriptions which has those functions

* Create .hrl files for the parsers and include the functions they need from the others, [like you can see here](https://github.com/tortelio/eics/tree/parser/include)