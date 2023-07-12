### Tasks:

- Privacy
    - [ ] Write a "Privacy Considerations" section for your document, taking into account the <a rel="nofollow" class="external text" href="https://www.w3.org/TR/security-privacy-questionnaire/">Self-Review Questionnaire: Security and Privacy</a>, <a rel="nofollow" class="external text" href="https://www.w3.org/TR/fingerprinting-guidance/">Mitigating Browser Fingerprinting in Web Specifications</a>, and <a rel="nofollow" class="external text" href="https://www.rfc-editor.org/rfc/rfc6973.html">RFC6973</a>
    - [ ] <a rel="nofollow" class="external text" href="https://github.com/w3cping/privacy-request/issues/new/choose">request a review via GitHub</a> from the <a rel="nofollow" class="external text" href="https://www.w3.org/Privacy/">Privacy Interest Group</a>
- Security
    - [ ] Write a "Security Considerations" section for your document, taking into account the <a rel="nofollow" class="external text" href="https://www.w3.org/TR/security-privacy-questionnaire/">Self-Review Questionnaire: Security and Privacy</a>
    - [ ] <a rel="nofollow" class="external text" href="https://github.com/w3c/security-request/issues/new/choose">request a review via GitHub</a>

## [Self-Review Questionnaire: Security and Privacy](https://w3ctag.github.io/security-questionnaire/)

This questionnaire is based on [the TAG security questionnaire](https://w3ctag.github.io/security-questionnaire/).

01.  What information does/might this feature expose,
     and for what purposes?

DAPT is intended to be a resource consumed by browsers for the provision of audio description where t

02.  Do features in your specification expose the minimum amount of information
     necessary to implement the intended functionality?
03.  Do the features in your specification expose personal information,
     personally-identifiable information (PII), or information derived from
     either?

Names within content: expect the information to be public via other routes anyway.

04.  How do the features in your specification deal with sensitive information?

No sensitive information expected to be present.

05.  Do the features in your specification introduce state
     that persists across browsing sessions?

No.

06.  Do the features in your specification expose information about the
     underlying platform to origins?

Depends potentially on the platform's support for different choices of audio format.

07.  Does this specification allow an origin to send data to the underlying
     platform?

tbc

08.  Do features in this specification enable access to device sensors?

no

09.  Do features in this specification enable new script execution/loading
     mechanisms?

no

10.  Do features in this specification allow an origin to access other devices?

no

11.  Do features in this specification allow an origin some measure of control over
     a user agent's native UI?

no

12.  What temporary identifiers do the features in this specification create or
     expose to the web?

none

13.  How does this specification distinguish between behavior in first-party and
     third-party contexts?

There is no mandatory support required for 3rd party resources: everything can be 1st party.

14.  How do the features in this specification work in the context of a browser’s
     Private Browsing or Incognito mode?



15.  Does this specification have both "Security Considerations" and "Privacy
     Considerations" sections?
16.  Do features in your specification enable origins to downgrade default
     security protections?
17.  What happens when a document that uses your feature is kept alive in BFCache
     (instead of getting destroyed) after navigation, and potentially gets reused
     on future navigations back to the document?
18.  What happens when a document that uses your feature gets disconnected?
19.  What should this questionnaire have asked?
