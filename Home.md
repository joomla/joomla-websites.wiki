# Welcome to the joomla-websites wiki!

### Language Strings

AcyMailing subscription consent message:

String: ACYM_I_AGREE_PRIVACY

Value: `I consent to The Joomla Project to collect, process, store and use my personal data in connection with the receipt by email of the Joomla Newsletter.<br />Read the <a href="https://www.joomla.org/privacy-policy.html" target="_blank" rel="noopener">Privacy Policy</a>`

Joomla registration form consent message:

String: PLG_SYSTEM_PRIVACYCONSENT_NOTE_FIELD_DEFAULT

Value: `By signing up to this web site and agreeing to the Privacy Policy you agree to this web site storing your information. </br>\nThe Privacy Policy can be found <a class="alert-link" href="https://www.joomla.org/privacy-policy.html" target="_blank">here</a>.`

### Content Security Policy
**hCaptcha**
The hCaptcha implementations requires the following CSP additions.
* script-src should include https://hcaptcha.com https://*.hcaptcha.com
* frame-src should include https://hcaptcha.com https://*.hcaptcha.com
* style-src should include https://hcaptcha.com https://*.hcaptcha.com 
* connect-src should include https://hcaptcha.com https://*.hcaptcha.com 
