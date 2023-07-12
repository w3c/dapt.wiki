###  Requirements for Internationalisation review:

- [ ] Read the <a rel="nofollow" class="external text" href="https://www.w3.org/International/review-request">Request a review</a> page
- [ ] work through the <a rel="nofollow" class="external text" href="https://www.w3.org/International/i18n-drafts/techniques/shortchecklist">Short Checklist</a>
- [ ] <a rel="nofollow" class="external text" href="https://github.com/w3c/i18n-request/issues/new/choose">request a review via GitHub</a>

## Checklist

This short review is for the following spec: [DAPT](https://www.w3.org/TR/dapt/).

1. [x] _If the spec (or its implementation) contains any natural language text that will be read by a human (this includes error messages or other UI text, JSON strings, etc, etc),_ **ensure that there’s metadata about and support for basic things such as language and text direction**.  Also check the detailed guidance for [Language](https://www.w3.org/TR/international-specs/#resource) and [Text direction](https://www.w3.org/TR/international-specs/#text_direction).

- DAPT is based off TTML and inherits all the internationalization features
- Language indication is core to DAPT. Multiple languages can be indicated when text is in different languages (e.g. containing original text and after translation). There are additional discussions regarding indicating the original language even when the original text is no longer present, see https://github.com/w3c/dapt/issues/148. 
- Text direction is being considered in issue https://github.com/w3c/dapt/issues/163. 
    
2. [x] _If the spec (or its implementation) allows content authors to produce typographically appealing text, either in its own right, or in association with graphics._ **take into account the different typographic styles used around the world (for things such as line-breaking, text justification, emphasis or other text decorations, text selection and units, etc.)**  Also check the detailed guidance for [Typographic support](https://www.w3.org/TR/international-specs/#typography).

- The focus of DAPT is the interchange of documents and not their visual rendering. However, if one wants to render a script with styles, the vocabulary and semantics of TTML can be used. This is includes text decoration, vertical text, font, positioning, ...

3. [x] _If the spec (or its implementation) allows the user to point into text, creates text fragments, concatenates text, allows the user to select or step through text (using a cursor or other methods), etc._ **make allowances for the ways different scripts handle units of text**.  Also check the detailed guidance for [Text-processing](https://www.w3.org/TR/international-specs/#operations).

    - [x] Not applicable. DAPT, just like TTML, uses markup to separate/identify text content.

4. [x] _If the spec (or its implementation) allows searching or matching of text, including syntax and identifiers_ **understand the implications of normalisation, case folding, etc**.  Also check the detailed guidance for [Text-processing](https://www.w3.org/TR/international-specs/#operations).

    - [x] Not applicable

5. [x] _If the spec (or its implementation) sorts text_ **ensure that it does so in locally relevant ways**. Also check the detailed guidance for [Text-processing](https://www.w3.org/TR/international-specs/#operations).

    - [x] Not applicable

6. [x] _If the spec (or its implementation) captures user input_ **ensure that it also captures metadata about language and text direction, and that it accommodates locale-specific input methods**. 

    - DAPT does not specifiy an input method but a DAPT document represents the output of a capture by a user of what happens in an audio/video program. DAPT provides syntax and semantics for users to add metadata about the capture, such as the language, text-direction, and various annotations. We are discussing how to make these annotations clear about directionality https://github.com/w3c/dapt/issues/164.

7. [x] _If the spec (or its implementation) deals with time in any way that will be read by humans and/or crosses time zone boundaries_  **ensure that it will represent time as expected in locales around the world, and manage the relationship between local and global/absolute time**. Also check the detailed guidance for [Local dates, times and formats](https://www.w3.org/TR/international-specs/#locale).

    - [x] Not applicable. DAPT does not use wall-clock times.

8. [x] _If the spec (or its implementation) allows any character encoding other than UTF-8._  **make sure you have a convincing argument as to why, and then ensure that the character encoding model is correct**.   Also check the detailed guidance for [Characters](https://www.w3.org/TR/international-specs/#characters).

    - [x] Not applicable. DAPT requires UTF-8.

9. [ ] _If the spec (or its implementation) defines markup_  **ensure support for internationalisation features and avoid putting human-readable text in attribute values or plain-text elements**.  Also check the detailed guidance for [Markup & syntax](https://www.w3.org/TR/international-specs/#markup).

    - DAPT uses the vocabulary from TTML. Some elements like ttm:desc only allow plain-text but all other elements used in DAPT support inner markup.

10. [x] _If the spec (or its implementation) deals with names, addresses, time & date formats, etc_  **ensure that the model is flexible enough to cope with wide variations in format, levels of data, etc**.   Also check the detailed guidance for [Local dates, times and formats](https://www.w3.org/TR/international-specs/#locale).

    - DAPT does not deal with addresses, or date formats. Names can be specified for actors or characters and are free-form text, which should support wide variations. All times are media times, and no time zones are involved.

11. [x] _If the spec (or its implementation) describes a format or data that is likely to need localization._  **ensure that there’s an approach in place which allows effective storage and labelling of, and access to localised alternatives for strings, text, images, etc**.  

    - The design of DAPT is effectively to accommodate effective storage, labelling of, and access to localised script events in the context of dubbing and audio description.

12. [ ] _If the spec (or its implementation) makes any reference to or relies on any cultural norms_  **ensure that it can be adapted to suit different cultural norms around the world (ranging from depictions of people or gestures, to expectations about gender roles, to approaches to work and life, etc)**.

    Comments go here.
    - [ ] Not applicable

Short i18n review checklist is [here](https://www.w3.org/International/i18n-drafts/techniques/shortchecklist.html)
