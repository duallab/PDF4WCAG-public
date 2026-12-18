# Hancom Launches OpenDataLoader Accessure as Open Source Worldwide to Auto-Tag PDFs for Accessibility, Alongside a Commercial Enterprise Edition

**Highlights**

* Auto-tagging, which turns untagged PDFs into Tagged PDFs, and PDF to formatted HTML are released free under the Apache 2.0 license
* Built on the [OpenDataLoader PDF](https://opendataloader.org/) engine, which has more than [30,000 GitHub](https://github.com/opendataloader-project/opendataloader-pdf) stars and an overall score of 0.907 on the project's public benchmark (OpenDataLoader PDF, hybrid mode)
* Co-developed by [Hancom](https://www.hancom.com/en), a PDF Association member, and [Dual Lab](https://pdf4wcag.com/company/), the developer of [veraPDF](https://verapdf.org/) and a leader in PDF standardization, to help organizations work through their existing PDFs ahead of the April 2027 U.S. ADA Title II deadline
* [Accessure Enterprise](https://github.com/opendataloader-project/opendataloader-pdf-accessure), a commercial edition with an advanced AI model (Hancom Semantix Engine) and tools to review and edit tags, is also available
  
![](../../../assets/img/accessure-1-0/image.png)

<p style="text-align: center; margin-top: -8px; color: #726669; font-size: 14px;">
  OpenDataLoader Accessure, the PDF accessibility auto-tagging tool Hancom released as open source
</p>

SEOUL, South Korea, Dec. 18, 2026 \-- Hancom Inc. ("Hancom") today released [OpenDataLoader Accessure](https://opendataloader.org/accessure) ("Accessure"), a PDF accessibility tool, as open source worldwide. Accessure reads the structure of untagged PDFs, records it automatically as tags, and produces Tagged PDFs, the foundation of accessible documents that assistive technologies such as screen readers can use.

Its core features, auto-tagging and PDF to formatted HTML (HTML output that keeps the original formatting), are available under the Apache 2.0 license, free for anyone in the world to use, including for commercial purposes. Document structure analysis is handled by **OpenDataLoader PDF**, Hancom's open-source AI data extraction tool, which was updated to version 2.0 in March and has more than 30,000 GitHub stars. 

>***Hancom**, a member of the PDF Association, developed **Accessure** with **Dual Lab**, which has helped lead PDF standardization at the PDF Association. **Dual Lab** is the developer of the PDF validator **veraPDF**, and **Accessure** follows the **PDF Association's Well-Tagged PDF specification.***

## A Backlog Too Large to Fix by Hand

Under its ADA Title II (Americans with Disabilities Act, Title II) rule, the U.S. Department of Justice (DOJ) applies the web accessibility standard WCAG 2.1 AA to the web content and documents of state and local governments. The compliance deadline is April 2027 for governments serving populations of 50,000 or more, and April 2028 for all other entities. Federal agencies are already required under Section 508 of the Rehabilitation Act to make their information and communication technology, including electronic documents, accessible.

The challenge lies in documents that are already published. Most of the PDFs that public bodies and businesses have built up over the years have no tags, and fixing them one at a time by hand cannot keep up with the volume. Hancom has released its auto-tagging technology as open source to give large collections of existing PDFs a starting point for accessibility work. Organizations can run auto-tagging on their own servers without a commercial SDK or an external API, and their staff can focus on reviewing the results.

Hancom plans to start with the U.S. public and enterprise markets and then expand into Europe. In the EU, the European Accessibility Act (EAA) has applied to digital products and services sold in the EU since June 28, 2025, with EN 301 549 as its technical standard.

## Available as open source

* **Auto-tagging:** Detects headings, paragraphs, lists, tables and reading order, records them in the PDF as tags, and turns untagged PDFs into Tagged PDFs.
* **PDF to formatted HTML:** Converts each element into HTML that keeps its position on the page and its font size, weight and color.
* **Proven extraction engine:** OpenDataLoader PDF recorded an overall score of 0.907 in hybrid mode on the project's public benchmark (200 documents). This figure reflects the data extraction performance of OpenDataLoader PDF, not Accessure.
* **Local processing:** Documents are never sent outside. In local mode, OpenDataLoader PDF processes more than 60 pages per second on CPU alone, with no GPU (measured on Apple M4).

For public bodies and businesses that handle documents at scale, Hancom offers Accessure Enterprise separately. Enterprise provides tools to review and edit auto-generated tags with ease, helping users determine final conformance more easily.

## Added in Enterprise

* **veraPDF-based validation:** Shows, item by item, which rules of PDF/UA (ISO 14289), the international standard for accessible PDF, are not met and where, with downloadable reports.
* **Tag review and editing:** Lets people check every auto-generated tag on screen and make corrections in place, such as adding alternative text to images.
* **PDF/UA export:** Exports reviewed documents as PDF/UA-1 or PDF/UA-2.
* **Hancom Semantix Engine:** Improves the quality of optical character recognition (OCR), document layout analysis (DLA), table structure recognition (TSR), image captioning, and chart and formula recognition.
* **Installation on your own servers:** Runs self-hosted, so documents never leave the organization.

*"PDF accessibility starts with an accurate understanding of a document's structure,"* **said Jihwan Jung** **\[확인 필요: CTO 영문 표기\]**, **Chief Technology Officer of Hancom.** *"Accessure builds on the layout analysis and reading order detection of OpenDataLoader PDF, which has more than 30,000 GitHub stars, and automatically converts a document's headings, paragraphs, lists and tables into tags that follow the PDF Association's Well-Tagged PDF specification. We have released the core auto-tagging technology as open source so that anyone can start accessibility work, and for public bodies and businesses that handle documents at scale, we have also built an enterprise environment that covers veraPDF-based validation and human review. Hancom will keep working to lower barriers to information access with document AI in the global market."*

Accessure open source can be downloaded from GitHub ([github.com/opendataloader-project/opendataloader-pdf-accessure](http://github.com/opendataloader-project/opendataloader-pdf-accessure)) and is also available as a Maven package. Product information is available at [opendataloader.org/accessure](http://opendataloader.org/accessure), and Enterprise inquiries can be sent to **open.dataloader@hancom.com**. Automated tagging and validation results alone do not guarantee conformance with accessibility standards such as PDF/UA and WCAG or with related laws and regulations; the final determination of conformance rests with the user.

## About OpenDataLoader

**OpenDataLoader** is an open-source project that releases, under the Apache 2.0 license, OpenDataLoader PDF, which turns PDFs into structured data for AI and RAG (retrieval-augmented generation), and Accessure, a PDF accessibility tool. It is developed by Hancom (KOSDAQ: 030520), a Korean AI company founded in 1990\. [opendataloader.org](http://opendataloader.org)
