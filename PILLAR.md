# The Privacy Pillar

*Version 0.1, draft, December 30, 2026. Goes with version 0.1 of the [Privacy Manifesto](MANIFESTO.md).*

This pillar helps a team design, build and review a product that keeps the ten commitments of the Privacy Manifesto. It is for architects, developers, product owners, and the people who review their work.

It follows the form of the well-architected frameworks that cloud providers publish: design principles, questions, best practices and risk levels. AWS and Azure have no pillar for privacy, and Google Cloud covers it together with security and compliance. Security protects data from people who shouldn't have it. Privacy also asks whether you should have it yourself, and a product can be very secure and still know far too much.

The pillar works with any cloud, or none. It is independent of AWS, Microsoft and Google. It isn't legal advice, and following it doesn't replace the law that applies to you.

## Contents

- [Design principles](#design-principles)
- [How to read the practices](#how-to-read-the-practices)
- [PRIV 1. How do you decide what personal data to collect?](#priv-1-how-do-you-decide-what-personal-data-to-collect)
- [PRIV 2. How do you make sure people can refuse?](#priv-2-how-do-you-make-sure-people-can-refuse)
- [PRIV 3. How do you make privacy the starting point for everyone?](#priv-3-how-do-you-make-privacy-the-starting-point-for-everyone)
- [PRIV 4. How do you keep data to the purpose it was given for?](#priv-4-how-do-you-keep-data-to-the-purpose-it-was-given-for)
- [PRIV 5. How do you earn money without selling personal data?](#priv-5-how-do-you-earn-money-without-selling-personal-data)
- [PRIV 6. How do you build so that you can't look?](#priv-6-how-do-you-build-so-that-you-cant-look)
- [PRIV 7. How do you tell people the truth?](#priv-7-how-do-you-tell-people-the-truth)
- [PRIV 8. How do you let data and people go?](#priv-8-how-do-you-let-data-and-people-go)
- [PRIV 9. How do you answer for everyone you involve?](#priv-9-how-do-you-answer-for-everyone-you-involve)
- [PRIV 10. How do you prove it?](#priv-10-how-do-you-prove-it)
- [Trade-offs with other pillars](#trade-offs-with-other-pillars)
- [Running a review](#running-a-review)
- [Publishing the result](#publishing-the-result)
- [Sources](#sources)

## Design principles

1. **Data you don't have can't leak.** Not collecting is the strongest protection, and the cheapest.
2. **Prefer "can't" to "won't".** A design that makes misuse impossible is worth more than a policy that forbids it.
3. **Assume the answer is no.** Build the product so that it works well for someone who refuses everything optional.
4. **Give all data an end date.** Decide when it is deleted before you store the first record.
5. **Let machines check the promises.** If a promise can be tested, test it in every build.
6. **Say what you can't do.** An honest limit earns more trust than a perfect claim.

## How to read the practices

**Personal data** is anything about a person who can be identified, directly or by combining it with other data. It includes metadata, such as who contacted whom and when, and conclusions you draw about someone.

Each question covers the commitment with the same number. Each practice has a risk level, which says how much harm is likely if it is missing:

- **High:** people can lose control of their data, or be misled about it.
- **Medium:** the harm is smaller, or another practice limits it.
- **Low:** an improvement worth making once the rest is in place.

## PRIV 1. How do you decide what personal data to collect?

- **PRIV01-BP01 Keep an inventory (High).** List every kind of personal data: what it is, why you need it, where it is stored, who can read it, who receives it and when it is deleted. Check the list against the database schema and the code, not against memory.
- **PRIV01-BP02 Tie every field to a feature (High).** Write down what stops working without it. If nothing does, remove the field. Mark the remaining optional fields as optional.
- **PRIV01-BP03 Ask for the fact, not the document (High).** To know whether someone is over 18, get a yes or no from a service or credential that can confirm it, and store only that answer. If a law makes you keep a document, store it apart from everything else, with few readers and an end date.
- **PRIV01-BP04 Count metadata as personal data (High).** Times, sizes, addresses and connections between people can reveal as much as content. Put them in the inventory and reduce them too, for example by padding encrypted data so that its size says less.
- **PRIV01-BP05 Collect at the lowest useful precision (Medium).** Use the country instead of the location, or the age group instead of the date of birth.
- **PRIV01-BP06 Review every new field (Medium).** A change that collects, sends or keeps something new about a person updates the inventory in the same change, or isn't merged.

**Common mistakes:** collecting now and deciding later what it is for; requiring a phone number where an email address is enough; uploading someone's whole contact list to find one friend.

**Evidence:** the inventory, or a public version of it; a list of fields you removed.

## PRIV 2. How do you make sure people can refuse?

- **PRIV02-BP01 Separate what you need from what you want (High).** Ask for consent only for what the service can do without, one purpose at a time. Never hide it in the terms of use.
- **PRIV02-BP02 Make both answers equal (High).** "Yes" and "no" are on the same screen, in the same style, and take the same number of clicks.
- **PRIV02-BP03 Test the product with everything refused (High).** Run your main end-to-end tests as someone who denied every optional permission. A failure is a bug.
- **PRIV02-BP04 Put no price on refusing (High).** A paid plan can offer more features. It can't be the only way to avoid being tracked.
- **PRIV02-BP05 Make changing one's mind as easy as agreeing (High).** Withdrawing consent takes effect in every system, including those of your suppliers.
- **PRIV02-BP06 Remember the answer (Medium).** Don't ask the same question again unless the person comes back to it.

**Common mistakes:** a bright "Accept all" next to a gray "More options"; an app that won't start without the contact list; a refusal button worded to make people feel guilty.

**Evidence:** screenshots of every request for consent; results of the tests with everything refused; how often people refuse. If almost nobody does, check the design before you call it a success.

## PRIV 3. How do you make privacy the starting point for everyone?

- **PRIV03-BP01 Start with the most private setting (High).** Sharing, public profiles, personalization and optional usage reports are off until someone turns them on.
- **PRIV03-BP02 Give every plan the same protection (High).** Encryption, export, deletion and the right to refuse are the same on the free plan.
- **PRIV03-BP03 Keep people's choices through updates (High).** A new version never turns on sharing or resets a setting. New features that use personal data start switched off.
- **PRIV03-BP04 Take extra care with people who can't choose freely (High).** Children, pupils, patients and employees often can't refuse, whatever the screen says. Leave out everything optional for them instead of asking.
- **PRIV03-BP05 Make sharing visible and reversible (Medium).** Show who can see something, let access expire, and let people end it. Say plainly that this can't take back what someone has already seen.
- **PRIV03-BP06 Protect people from each other (Medium).** Show other users only what they need. For example, don't show one member's IP address to another, and don't let a sign-in page reveal whether an email address has an account.

**Common mistakes:** offering encryption only to business customers; switching on a new "smart" feature for everyone and announcing it afterwards.

**Evidence:** a list of default settings; a test that checks them; a comparison of plans that shows no difference in protection.

## PRIV 4. How do you keep data to the purpose it was given for?

- **PRIV04-BP01 Enforce the purpose in the system (High).** Record the purpose with the data, and give each service and team access only to what its purpose needs. A sentence in a policy isn't enough.
- **PRIV04-BP02 Ask before any new use (High).** This also covers data you already have. Don't treat continued use of the product as agreement.
- **PRIV04-BP03 Keep personal data out of AI training (High).** Use it only for people who chose to take part. Hold your suppliers' models to the same rule, and say so in the contract.
- **PRIV04-BP04 Don't guess sensitive things (High).** Don't work out someone's health, beliefs, sexuality or money problems from their behavior. Treat every other conclusion about a person as personal data that they can see and delete.
- **PRIV04-BP05 Don't join what was collected apart (Medium).** Avoid one identifier across products, and require a review before two data sets are combined.
- **PRIV04-BP06 Measure the product without following people (Medium).** Count events in total, on your own systems, without an identifier that lasts from visit to visit.

**Common mistakes:** using a phone number given for account security to target ads; copying production data into a test system; "to improve our services" as a purpose.

**Evidence:** the purposes in the inventory; access rules per purpose; the AI clause in supplier contracts.

## PRIV 5. How do you earn money without selling personal data?

- **PRIV05-BP01 Publish how you make money (High).** One paragraph that a customer understands. If the product is free, say who pays for it.
- **PRIV05-BP02 Don't sell, rent or trade personal data (High).** This includes swapping it for services or discounts, and "anonymous" data that can be linked back to a person.
- **PRIV05-BP03 Show ads by context only (High).** Choose an ad by the page it is on, not by who is reading.
- **PRIV05-BP04 Remove other companies' trackers (High).** Look for advertising pixels, analytics scripts, embedded videos, fonts and mobile SDKs that report your visitors. Allow connections only to a known list of hosts, for example with a Content Security Policy, and fail the build when a new one appears.
- **PRIV05-BP05 Plan for a sale or a shutdown (Medium).** Bind any buyer to the promises made to your customers. Tell people before their data changes hands, in time to delete it.
- **PRIV05-BP06 Check your targets (Medium).** Don't reward a team for collecting more data or for getting more people to click "Accept".

**Common mistakes:** saying "we don't sell your data" while giving it to partners; adding a marketing script without a review.

**Evidence:** the published paragraph; the list of hosts that your pages and apps contact, which anyone can check.

## PRIV 6. How do you build so that you can't look?

- **PRIV06-BP01 Encrypt on the person's device (High).** If the server doesn't need to read the content, it should never receive the content or the key. Decide this early, because it is hard to add later.
- **PRIV06-BP02 Use proven cryptography (High).** Use established algorithms and libraries. Have an independent expert review the design before real data depends on it.
- **PRIV06-BP03 Build no secret way in (High).** No hidden master key, for staff or for governments. If people can recover their account, say who else could use the same path.
- **PRIV06-BP04 Limit staff access (High).** Where staff have to read personal data, access is approved for a reason, ends by itself and is recorded. Show the record to the customer where you can.
- **PRIV06-BP05 Encrypt everything else too (High).** Encrypt data in transit, on disk and in backups. Keep the keys apart from the data.
- **PRIV06-BP06 Keep personal data out of logs (High).** The same goes for web addresses, error reports and support tools. Log an internal number instead of a name.
- **PRIV06-BP07 Test for leaks (Medium).** In an automated test, enter known secrets into the product, then search the database and the logs for them. Finding one fails the build.
- **PRIV06-BP08 Give authorities only what the law requires (Medium).** Check every request, refuse those that go too far, and tell the person unless the law forbids it. Publish how many requests you get.

**What it costs:** if only the person holds the key, a lost password can mean lost data. Say so at sign-up, not when it happens. Some features, such as search on the server, need another design or have to be left out.

**Common mistakes:** calling encryption "end-to-end" when the server holds the keys; permanent production access for developers; full request bodies in the logs.

**Evidence:** a description of which data you can and can't read; the expert's report or its summary; results of the leak test.

## PRIV 7. How do you tell people the truth?

- **PRIV07-BP01 Write for the reader (High).** Start with a short summary, then say what you can read, why, who else gets it and for how long. Use words that a customer would use.
- **PRIV07-BP02 State the limits (High).** Say what your protection can't prevent. For example, a web app that encrypts in the browser still depends on the server sending honest code.
- **PRIV07-BP03 Test the privacy notice (High).** Compare the retention times, cookies and suppliers in the text with the real configuration in every build. If they differ, the build fails.
- **PRIV07-BP04 Announce changes before they apply (High).** Say what changes and what people can do about it. Keep the earlier versions available.
- **PRIV07-BP05 Explain at the right moment (Medium).** Put one sentence next to the field or the permission request, where people decide.
- **PRIV07-BP06 Say who you are (Medium).** Name the company, its country and a contact that a person reads.

**Common mistakes:** "we may share data with trusted partners"; "military-grade encryption"; a notice that describes every product the company has and none in particular.

**Evidence:** the notice with its earlier versions; the test that compares it with the configuration.

## PRIV 8. How do you let data and people go?

- **PRIV08-BP01 Delete on schedule (High).** Every kind of data has an end date, and an automatic job deletes it. This includes logs. For example, remove IP addresses from a security log after 90 days and delete technical logs after 30.
- **PRIV08-BP02 Let people delete their account themselves (High).** In the product, without a phone call or a chat. Delete the data; don't just hide the account.
- **PRIV08-BP03 Delete the copies (High).** Include suppliers, caches and exports. Publish how long backups last, and repeat the deletions after restoring one.
- **PRIV08-BP04 Let people take their data with them (High).** Export everything they put in, in a documented format that works without your product.
- **PRIV08-BP05 Let people see what you hold (High).** Show the account, the devices and the activity in the product. Answer the remaining questions within a time you publish.
- **PRIV08-BP06 Say what stays behind (Medium).** When someone leaves a shared space, say what the others keep, and remove the name from what remains where you can.
- **PRIV08-BP07 Help people who lost access (Medium).** They can still ask for deletion. Confirm who they are without collecting new documents, and without making it easy to delete someone else's account.

**Common mistakes:** "we keep data as long as necessary"; a delete button that only deactivates; an export without attachments or history.

**Evidence:** the retention table; the age of the oldest record of each kind; the time from a deletion request to the last copy being gone.

## PRIV 9. How do you answer for everyone you involve?

- **PRIV09-BP01 Publish every recipient (High).** Name each supplier that gets personal data, what it gets, in which country and for how long.
- **PRIV09-BP02 Send the minimum (High).** Give each supplier only what its task needs. For example, a password can be checked against known leaks by sending only the first characters of its hash.
- **PRIV09-BP03 Turn off what suppliers collect for themselves (High).** Check the default settings. Email services often record who opens a message and which links they use.
- **PRIV09-BP04 Put it in the contract (High).** No use for the supplier's own purposes, no AI training, deletion at the end, and quick notice of a leak.
- **PRIV09-BP05 Protect people who never signed up (High).** Someone may be invited, mentioned, called or photographed by your customer. Use their data only for that, delete it when it has served its purpose, and give them the same rights.
- **PRIV09-BP06 Review packages and SDKs before they ship (Medium).** Check what they send and to whom, and repeat the check on updates.
- **PRIV09-BP07 Ask whether you need the supplier (Low).** One recipient fewer is one risk fewer.

**Common mistakes:** a list of "categories of partners" instead of names; storing the email address of an invited person forever.

**Evidence:** the public list of suppliers with the date of its last change; the settings you turned off.

## PRIV 10. How do you prove it?

- **PRIV10-BP01 Make one person responsible (High).** They answer for the commitments in public and can stop a release.
- **PRIV10-BP02 Look for privacy threats in the design (High).** Do it before building, and again after large changes. [LINDDUN](https://linddun.org/) is a method made for this, with seven types of privacy threats.
- **PRIV10-BP03 Let independent experts check (High).** Publish at least a summary, including what they found and what is still open.
- **PRIV10-BP04 Prepare for a leak (High).** Decide in advance who does what. Tell the people affected quickly what was exposed, what it means for them and what they can do.
- **PRIV10-BP05 Publish your answers (High).** Use the [Privacy checklist](PRIVACY-CHECKLIST.md), and update it at least once a year.
- **PRIV10-BP06 Let others check too (Medium).** Publish the source code of the parts that handle personal data where you can, and give researchers a safe way to report problems.
- **PRIV10-BP07 Automate the proof (Medium).** Run the tests from PRIV 2, 3, 5, 6 and 7 in every build, so that a promise can't be broken unnoticed.

**Common mistakes:** a certificate that covers the office but not the product; calling a leak "a security incident" without saying what was lost.

**Evidence:** the published answers; the reports; the history of both.

## Trade-offs with other pillars

| Pillar | Where it conflicts with privacy | What to do |
|---|---|---|
| Security | Finding attacks needs logs about people | Keep them for a short time, let few people read them, and remove IP addresses first |
| Reliability | Backups keep what people deleted | Publish how long backups last, and repeat deletions after a restore |
| Operational excellence | Support is easier when staff can see everything | Use correlation numbers, and let the customer grant access for a limited time |
| Performance efficiency | Encryption on the device takes time and limits what the server can do | Do the heavy work in the background, and search on the device |
| Cost optimization | Reviews and tests cost money | Count the savings too: less data to store, protect and hand over |
| Sustainability | Rarely conflicts | Less stored data also uses less energy |

When a trade-off goes against privacy, write down the reason, who decided it and when it will be looked at again.

## Running a review

1. **Choose one product**, and gather the people who design, build, run and support it.
2. **Go through the ten questions.** For each practice, answer: in place, partly, missing, or not applicable with a reason. Look at the evidence instead of relying on memory.
3. **List the issues.** A missing or partial High practice is a high-risk issue. A missing or partial Medium practice is a medium-risk issue.
4. **Plan.** Give each high-risk issue an owner and a date. Start with those that affect the most people or the most sensitive data.
5. **Repeat** once a year, and before any large change to what you collect or whom you share it with.

The issues decide the answer you give for each commitment:

| Answer | Meaning |
|---|---|
| **Kept** | The question has no high-risk issues |
| **Partly** | It has high-risk issues, and each one has an owner and a public date |
| **Not yet** | It has high-risk issues without a plan |

## Publishing the result

Copy the [Privacy checklist](PRIVACY-CHECKLIST.md) into your project's repository. It has a checkbox for every practice in this pillar, and a table at the top with your answer to each commitment.

- **In a repository:** tick a box by changing `[ ]` to `[x]`. The history of the file then shows how your answers changed over time.
- **In a GitHub issue:** paste the content of the file, and the boxes can be ticked with a click. This suits the review itself, when several people work through the list.
- **On a website:** if your code isn't public, publish at least the table with your answers and the evidence.

## Sources

Frameworks this pillar takes its form from:

- [AWS Well-Architected Framework: definitions](https://docs.aws.amazon.com/wellarchitected/latest/framework/definitions.html), including pillars and risk levels
- [Azure Well-Architected Framework: pillars](https://learn.microsoft.com/en-us/azure/well-architected/pillars)
- [Google Cloud Well-Architected Framework: security, privacy and compliance pillar](https://docs.cloud.google.com/architecture/framework/security)

Privacy law, guidance and methods to use alongside it:

- GDPR: [Article 5](https://gdpr-info.eu/art-5-gdpr/) (principles, including accountability), [Article 7(4)](https://gdpr-info.eu/art-7-gdpr/) (consent as a condition of a service) and [Article 25](https://gdpr-info.eu/art-25-gdpr/) (data protection by design and by default)
- [EDPB Opinion 08/2024](https://www.edpb.europa.eu/news/news/2024/edpb-consent-or-pay-models-should-offer-real-choice_en): in most cases, large online platforms can't get valid consent if the only choice is to consent or pay
- [NIST Privacy Framework 1.1](https://csrc.nist.gov/pubs/cswp/40/nist-privacy-framework-11/final) (December 2026): a voluntary tool for managing privacy risk
- [LINDDUN](https://linddun.org/): a method for finding privacy threats in a design

---

Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): share it, translate it and build on it, as long as you credit "The Privacy Pillar", link to [the original](https://github.com/CosminVana/Privacy-Manifesto) and say what you changed.
