## Introduction

This is a guide to help people stay anonymous on the internet. New sections are going to be added to the guide over time. This guide covers some advanced topics and technical details involving operating systems, web browsers, virtual private networks and other areas that involve privacy. Its target audience are people who already have a firm understanding of the basics of privacy and the terminology involved; it is not a privacy guide for beginners and was never intended as such. There are many great beginners privacy guides out there, for example [The Crypto Paper](https://cryptoseb.pw/paper.html) by Seb. If you are a beginner wanting to get involved with privacy, security and crypto, read that. For more in-depth theoretical knowledge on the subject take a look at the [Lectures section](https://github.com/Karegohan-And-Kamehameha/privacyguide/wiki/Useful-links#lectures) of the useful links in this guide, those are some really good lectures that can help you understand the theory behind the technologies involved. There are also many articles and guides on certain niche topics, such as removing spyware from Windows 7 and optimizing Open VPN, this guide does not aim to repeat all of the information in them, but rather provides links to those source of knowledge in the correct context, chaining them all together for a more holistic understanding of the problem.

## Threat model

The threat model used for this guide assumes a medium to high threat level. The methods described in the guide are enough to prevent companies from tracking you, to stop your ISP from snooping on your traffic, and to make it fairly hard (but not impossible) for government agencies to link you to your online activities. Basically, it is going to be enough of a headache for them to not bother with you for DMCA violations and other misdemeanors, but not enough to hide something highly illegal − that would require a completely different level of security, such as using Tails.

## Contributions

If you find this guide lacking in any aspect, please suggest your contributions via the issue tracker of this repository. For a contribution to be accepted it has to include justification of the suggested changes along with solid evidence in favor of your case. For example, if you are suggesting an additional setting change for Waterfox, it has to include the specifics of how the default setting threatens privacy and proof that changing the setting to the suggested value is not going to break any important functionality of the browser.  
For all other feedback and in case of questions do not hesitate to e-mail me or contact me on [Reddit](https://www.reddit.com/user/Karegohan_and_Kameha/).

-----BEGIN PGP PUBLIC KEY BLOCK-----
Version: GnuPG v2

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
s89c4YaIdP8=
=2nB1
-----END PGP PUBLIC KEY BLOCK-----