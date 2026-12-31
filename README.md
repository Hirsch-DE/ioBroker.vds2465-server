![Logo](admin/vds2465-server.png)
# ioBroker.vds2465-server

[![NPM version](https://img.shields.io/npm/v/iobroker.vds2465-server.svg)](https://www.npmjs.com/package/iobroker.vds2465-server)
[![Downloads](https://img.shields.io/npm/dm/iobroker.vds2465-server.svg)](https://www.npmjs.com/package/iobroker.vds2465-server)
![Number of Installations](https://iobroker.live/badges/vds2465-server-installed.svg)
![Current version in stable repository](https://iobroker.live/badges/vds2465-server-stable.svg)

[![NPM](https://nodei.co/npm/iobroker.vds2465-server.png?downloads=true)](https://nodei.co/npm/iobroker.vds2465-server/)

**Tests:** ![Test and Release](https://github.com/Hirsch-DE/ioBroker.vds2465-server/workflows/Test%20and%20Release/badge.svg)

## vds2465-server adapter for ioBroker

Receiver for VdS2465 Messages

The adapter receives messages from alarm transmission equipment (dialers) using the VdS2465-S2 protocol.
The following variants are supported:
1. Demand-based, unencrypted
2. Persistent (dedicated) connection, unencrypted
3. Demand-based, encrypted (AES-128-bit)
4. Persistent (dedicated) connection, encrypted (AES-128-bit)

With persistent connections, the adapter can query the status of inputs and outputs, and toggle the state of the outputs.

Relays are configured as objects within the adapter settings.

Additional data, such as the following, is processed:
- Priority
- Error messages
- Test messages
- Date and time
- Character strings
- Manufacturer identification
- Device characteristics
- Transport service identifier
- Telegram counter

The adapter also supports the "Service Request" function, which can be enabled on certain alarm transmission devices—even when using the legacy VdS2465 protocol.

[Readme in Deutsch](README_DE.md)

## Changelog
### 1.1.3
* (@GermanBluefox) The used port is reported to js-controller 8, which warns when a port is used twice
* (Hirsch-DE) devDependencies updated
### 1.1.2
* (Hirsch-DE) devDependencies updated
* (Hirsch-DE) Add node.js version 26 in testing
* (Hirsch-DE) change setTimeout in this.setTimeout
### 1.1.1
* (Hirsch-DE) Dependencies updated
* (Hirsch-DE) Minimum node.js version is 22.x
### 1.1.0
* (Hirsch-DE) devDependencies updated
* (Hirsch-DE) Änderung create in extendObject
* (Hirsch-DE) ConnectionStatus auf dem Device anzeigen
### 1.0.3
* (Hirsch-DE) Fix npm publish
* (Hirsch-DE) dependencies updated
### 1.0.2
* (Hirsch-DE) Packages updated
### 1.0.1
* (Hirsch-DE) Packages updated
* (Hirsch-DE) Design Anpassungen

[Older changelogs can be found there](CHANGELOG_OLD.md)

## License
MIT License

Copyright (c) 2022-2027 Hirsch-DE <github731@hirschfeldonline.de>

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.