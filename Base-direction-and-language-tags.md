## Can we determine the direction of a string from its language tag?

It has been proposed that we can obtain a definitive list of language tags which indicate a RTL base direction, and so there is no need for separate direction metadata.

A first problem here is that the list of language subtags grows over time.  This creates a requirement for applications consuming strings marked for language to constantly update the list of languages they associate with RTL base direction, otherwise interoperability will suffer.

Note that it’s not only the list of (currently 8,152) subtags that we should be concerned about here.  Some combinations of subtags may also signal a likely default of RTL base direction.  For example, ar-alalc97 indicates a latin script transliteration of Arabic text, and similarly -fonipa, -fonapa, -fonupa can be associated with languages that are normally written with RTL scripts.  Given that variants subtags are often created for historical orthographies, and that many languages have historically been written using the Arabic script (especially in Central Asia, but also in many other parts of Asia), there is scope for new language-variant pairings that would override the normal expectations for text direction for a given language subtag.  (For example, a possible new variant that indicates the  arabic orthography for Malayalam which was used at the start of the 20thC in madrasas, or the syriac orthography for Suriyani Malayalam, used widely by christians in the 19thC.)

In addition, users may create their own ways of indicating language variants that have an impact on direction.  For example, a recent list of language tags derived from CLDR included az-IR and az-IQ, which describe Azeri as used in Iran and Iraq, respectively.  There is no explicit information there, and if one assumes that this refers to Azeri written in the Arabic script (rather than Latin or Cyrillic) it may not be the case.

An additional complicating factor here, in addition to the fact that new language subtags or that relevant combinations of subtags make it hard to predict all possible language tags related to a RTL direction, is that the thing that labels strings for language is generally a human being.  This introduces a couple of additional issues.

A user may not see a need to label their strings in a way that distinguishes, for example, between Dhivehi written in Thaana (a RTL script), rather than in the competing Maldivian Latin script.  Because subtags after the language subtag in BCP47 language tags are intended for contrastive use, that may be adequate for their needs.  So we can’t guarantee that language tags supplied by a user’s choice are sufficiently accurate and detailed to always allow consumers of strings to choose the right base direction. 

Secondly, if the list of language subtags representing strings with a RTL base direction has a long tail, we can’t really expect that users will remember accurately which tags need additional script-related information and which don’t.

One response to that issue is to have a short list of common language tags that are recognised to be RTL without additional clarification, and then require users to provide script subtags for all others. For example, the list of tags exempt from using script tags could include all language tags that have suppressscript metadata in BCP47. (There are only 6 of them: ar, fa, ps, ur, dv, nqo. Three of those are macrolanguage subtags, and none of the subtags they represent (eg. arb, pbu, etc.) have suppressscript metadata.)

This strategy of requiring script tags has two issues. Firstly, users applying language tags may ignore the list, or may not remember which items need script subtags and which don’t. And secondly, we are subverting the rules of BCP47, which say that language tags should be kept as short as possible, and script tags should normally only be used in a contrastive manner. Here we would be requiring them a lot of the time, but only to service the extraction of directional information, not to necessarily contrast them with other strings. (This is not to mention the fact that typing script tags everywhere metadata is needed is a nuisance for content authors.)

So, we need to be concerned that (a) it is hard to be sure that we can exhaustively identify a list of language tags that indicate RTL base direction, and (b) we can’t be sure that the user creating the metadata will provide adequate accuracy and completeness when using language tags to allow the correct inferences to be made by the consumer from the language of the string.

There are, however, additional factors which complicate the situation further.

Language information may be missing, or misleading. Most formats don’t force the user to provide language tags, and if the user omits this metadata there are serious repercussions for the consumer when it needs to apply base direction.

Even worse, especially if the strings are harvested from form fields in HTML pages, the language data may exist but may be incorrect.  Take, for example, a situation where a user types a title of a book in Hebrew into a form field on an English page. It would be possible to derive the necessary base direction for the string (by running first-strong heuristics against the input text, or by obtaining the computed direction of the field if users manually setting the direction of the form field), however the language information (derived from that of the surrounding English language form) will be incorrect. If the language tag is the only thing that is stored, the consumer will get the wrong message about base direction, and all these strings will be incorrectly rendered.

Even in an HTML page solely in Arabic (or some other language using RTL script), it’s possible that the content author forgot to add language information to the page, or in some cases forgot to change it when they translated the page. Both these scenarios create a problem for encoding metadata about text direction.

Note, furthermore, that t is quite possible that, in the scenario where the language information is missing, the direction information is actually available, even though the language metadata is not.  However, BCP47 has no way to represent direction alone, and fudging by using an arbitrary script subtag such as "mystring"@und-Arab" is misrepresenting the data (it might be Hebrew, or Thaana, etc).

So, using language metadata to derive base direction can run into serious problems where the language metadata is missing or incorrect.

There are also significant differences between the amount of processing needed to derive direction from language, rather than from a separate metadata source.  

Even if a language tag contains a script subtag, it is necessary to parse the tag to extract the script, and then compare the script against a list that gives you the base direction.  If there is no script subtag, the list to scan may be quite long.  For a single string or even a few strings, this may be negligible.  However, we only really need to know the base direction (rather than testing the first strong character) in situations where the consumer would otherwise get it wrong – eg. where an Arabic string begins with a Latin letter, or where there are no strongly directional characters, such as telephone numbers).  On the other hand, if you have a resource full of strings, you should have language metadata for every string.  Because metadata trumps heuristics, in such a case you would never resort to heuristics, and would have to take the longer route of looking up and parsing the language tags for each and every string in the resource (rather than just checking for direction metadata), in order to determine the base direction.  This may not take long with modern computers, but it may be more of an issue for devices in the Web of Things.  It may also make it much more difficult for amateurs writing code, since they need to add a language tag parser in order to get simple information about the base direction of a string.

It may be useful to step back a little at this point.  We have been looking at whether it would make life easier to obtain base direction from language tags, but we have seen that there are logistical issues and human issues involved that actually make it more complicated than it initially seemed.  Even if we do make it happen, it seems that having separate direction-related metadata (only when needed), would offer a much simpler solution.

Other issues arise because language and direction are fundamentally and semantically different things, and they require somewhat incompatible models of representation for metadata.

Direction attributes in HTML, CSS, SVG, etc. allow you to explicitly apply dir=“auto” to some content.  You can’t do that using language tags – they aren’t designed to carry such information.

Apart from all the above, having to provide language tag values rather than dir attribute values when you want to change the language, is more complicated for content authors, and less amenable to validation checking.  It can also seem an odd thing to repeat the language if you only want to apply a directional override (eg. bdo), rather than change the language.

Further concerns arise if we were to attempt to rely on language tags for directional information for technologies beyond the detection of overall base direction for strings.  For example, in HTML, CSS, SVG, XML applications, etc.  

For one thing, direction controls should apply isolation to elements, so as to avoid 'spillover effects' related to the bidirectional algorithm in certain circumstances, such as for lists or adjacent numbers. This isolation comes with the HTML markup, can be specified by CSS, and is recommended when choosing Unicode formatting characters.  Without it, many things break in content that is bidirectional.  Language attributes in HTML and other markup don’t apply isolation.

Reengineering HTML to derive direction information from lang attributes would require a massive amount of change to HTML and its parser. Apart from adding support for the vital property of bidi isolation for bidi scripts to the handling of the lang attribute, inheritance models would need to be carefully coordinated, behaviour would need to be changed for more than just the dir attribute, including bdi, bdo, output, and form fields, CSS would need to be changed to enable partially matched selectors to be applied to tags with language attributes for any language, and even then computed values would need to be maintained and scripted separately anyway (eg. to allow the base direction to be changed for text in Chinese); etc, etc.

In addition to the engineering problem, having worked to help users understand how to work with bidi content for quite some time now, we should expect quite a bit of confusion to arise when there are different approaches available. And there'd be new things to learn, eg. users would need to begin using language tags for ISBN numbers or MAC addresses, where they didn't before.

## Can we add information to the language tag to express base direction?

It is possible to add private use extensions to language tags to express direction.  For example, the language tag aii-IQ-fonipa-x-dir-ltr indicates that, although this is Aramaic as spoken in Iraq, it is an IPA phonetic transcription which should have a base-direction of LTR.

This approach is different from what we discussed previously because effectively bolts directional information onto the language tag, rather than trying to infer the direction. Consumers can test for the presence of the extension tag, and if there can be fairly confident that the information it contains is correct.  It only needs to be used for cases where first-strong heuristics would otherwise fail, and its use being intentional it is likely to be correct.

Another advantage of this approach is that you can represent an auto value in addition to rtl and ltr.  This is because we are adding direction information to the language tag, rather than inferring it from the language tag.

The use of -x is not appropriate as a standard way to indicate direction, since its meaning is intended only for private agreements between designated parties. Used as a stop-gap, however, for a particular technology, it may be easier to handle than inferring direction from the language information in a language tag.

The suggestion was made that we could change BCP47 to carry a -d extension, for example  aii-IQ-fonipa-d-dir-ltr. This would work like the -x private use extension, but it would be greatly different in that it makes the mechanism for associating direction with language tags generally available to anyone using BCP47. (It would need to be proposed and accepted as an extension.)

The W3C Internationalization WG sees problems with this, since such an approach would conflict with well-established alternative approaches in use for HTML, CSS, SVG, XML vocabularies, and such.  We expect that this would create confusion.  We also note that it also requires use of language tags in places where a user really only wants to change the directional behaviour (such as when applying a bidi override).


## Summary

We feel it is inappropriate to use language tags to specify direction for the following reasons.

- [ ] it isn’t clear that the (constantly growing) list of language subtags and combinations of language subtag with other subtags would be able to produce an exhaustive list of language tags for which RTL direction is appropriate.
- [ ] it is expected that human use of language tags may fail to provide sufficient precision in the use of tags to clarify expected direction.
- [ ] language metadata may be unavailable, and if direction metadata is available there is no good way to represent it alone in language tags.
- [ ] language metadata may be incorrect, causing incorrect assignments of base direction by the consumer.
- [ ] there is a significant processing overhead involved in deriving direction from language tags that is not necessary if direction metadata is provided separately, and this may be significant for technologies such as WoT, or simple string processing applications.
- [ ] there are fundamental differences in what one is trying to achieve when using language metadata and direction metadata; for example, language tags cannot represent the auto value of direction.
