---
title: "IDS - Information Delivery Specification"
url: "/ids-information-delivery-specification/"
aliases: ["/IDS_-_Information_Delivery_Specification/"]
categories: []
lastmod: "2022-10-09T20:13:34Z"
---

Information Delivery Specification is an important [OpenBIM](/openbim/) technology. It is described by [buildingSMART International](/buildingsmart-international/) as follows:

*An Information Delivery Specification (IdS) is a computer interpretable document that defines the Exchange Requirements of model based exchange. It defines how objects, classifications, properties, and even values and units need to be delivered and exchanged. This can be a combination of Industry Foundation Classes (IFC), Domain Extensions, and additional classifications and properties (national agreements or company specific ones; either stored in bSDD or somewhere else). This is the standard to use to define your Level of Information Needs. It brings validation of IFC to the client, the modeler and the Software Tools that perform (automated) analyses. It is a core component that can be used as a contract to deliver the correct information. It holds the ability to create localized and use-case specific requirements for your projects and asset portfolio. The IDS is the solution for predictable and reliable data exchange workflows.*

[buildingSMART International website, 2022-07-27](https://technical.buildingsmart.org/projects/information-delivery-specification-ids/)

The Information Delivery Specification standard is in many way a replacement for [MVD - Model View Definitions](/mvd-model-view-definitions/). It is still (2022) a work in progress.

## Tools
- [IDS-Bolt](https://pabloagudo01.github.io/ids-bolt/) — offline buildingSMART IDS 1.0 validator in the browser (WebAssembly, no upload) and zero-dependency C++17 CLI for IFC2X3/IFC4/IFC4X3. Exports failures with GlobalId/#STEP ID to local CSV, printable HTML, JSON and SARIF 2.1.0. Passes 334/334 official buildingSMART IDS 1.0 test suite (native and WASM); [source](https://github.com/pabloagudo01/ids-bolt).

## See also
- [IfcOpenShell](/ifcopenshell/)
- [OSArch forum discussion](https://community.osarch.org/discussion/647/) on GSoC project implementing an [IDS creator](https://artomczak.pythonanywhere.com/create/)

## External Resources
- To get things started there is an [IDS creator](https://artomczak.pythonanywhere.com/create/) by friend of OSArch [ATomczak](https://community.osarch.org/profile/ATomczak)
- [Xids - Information delivery specifications for construction](https://www.xbim.it/xids) is an online tool to create IDS's (license is unclear)
- [USer:Moult](/USer:Moult/) has written a [guide to working with IDS](https://github.com/Moult/tmp-ids-spec)
- [buildingSMART clarification on MVD vs. IDS](https://www.buildingsmart.org/information-requirements/)
