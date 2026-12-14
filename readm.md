# Shodan দিয়ে MySQL খোঁজা: DevOps ও অনুমোদিত নিরাপত্তা পরীক্ষা

এই নোটে Shodan Search Engine ব্যবহার করে ইন্টারনেটে দৃশ্যমান MySQL সার্ভিস খোঁজা, নিজের সম্পদের ঝুঁকি যাচাই, এবং পাওয়া তথ্য থেকে প্রতিরক্ষামূলক পদক্ষেপ নেওয়া দেখানো হয়েছে। সব উদাহরণ শুধুমাত্র নিজের বা লিখিত অনুমতিপ্রাপ্ত সিস্টেমে ব্যবহার করুন। Shodan-এর ফলাফল কোনো সার্ভারে প্রবেশের অনুমতি নয়।

## Shodan কী দেখায়?

Shodan ইন্টারনেট-সংযুক্ত সার্ভিস থেকে সংগৃহীত তথ্যকে **banner** হিসেবে দেখায়। তাই কোনো ফলাফল পুরোনো হতে পারে, তথ্য অসম্পূর্ণ হতে পারে, অথবা সেটি আপনার নিয়ন্ত্রণাধীন নাও হতে পারে। ফলাফলকে তদন্তের সূত্র হিসেবে ধরুন; নির্দিষ্ট সিস্টেমের বর্তমান অবস্থা নিজের ইনভেন্টরি, ক্লাউড কনসোল এবং অনুমোদিত নেটওয়ার্ক পরীক্ষার মাধ্যমে যাচাই করুন।

## ওয়েবসাইটে MySQL সার্চ

Shodan-এ লগইন করে Search বক্সে নিচের query লিখুন:

```text
product:mysql
```

এটি Shodan-এর রেকর্ডে MySQL হিসেবে শনাক্ত সার্ভিস খোঁজে। MySQL সাধারণত TCP `3306` পোর্টে চলে, তাই পোর্ট দিয়ে আরও সীমিত করে দেখা যায়:

```text
product:mysql port:3306
```

নির্দিষ্ট দেশের ফলাফল দেখতে:

```text
product:mysql port:3306 country:BD
```

একটি নির্দিষ্ট পাবলিক IP-এর banner দেখতে সার্চে IP লিখুন; ফলাফল খুলে port, service banner, organization ও পর্যবেক্ষণের সময় দেখুন। IP বা banner দেখে মালিকানা নিশ্চিত হয় না। দেশের ফিল্টারও সম্পদের মালিকানা বা আপনার অনুমতির প্রমাণ নয়।

> বাস্তব query-তে live IP না দিয়ে নিজের প্রতিষ্ঠানের অনুমোদিত সম্পদ দিয়ে পরীক্ষা করুন। README-তে দেখানো query-গুলো সাধারণ উদাহরণ; ফলাফল সময়ের সঙ্গে বদলায়।

## বাস্তব DevOps উদাহরণ: নিজের MySQL ভুল করে পাবলিক হয়েছে কি না

ধরা যাক, `Example Ltd.`-এর DevOps টিমের একটি production MySQL VM ভুল firewall rule-এর কারণে ইন্টারনেট থেকে দেখা যাচ্ছে কি না তা যাচাই করছে।

1. ক্লাউড ইনভেন্টরি থেকে অনুমোদিত public IP বা CIDR বের করুন।
2. নিজের সম্পদে সীমিত query চালান (Shodan-এর `net` filter-এ আপনার অনুমোদিত IP/CIDR বসান):

   ```text
   product:mysql net:203.0.113.10
   ```

   `203.0.113.10` হলো ডকুমেন্টেশনের জন্য সংরক্ষিত উদাহরণ IP; বাস্তবে আপনার প্রতিষ্ঠানের নিজস্ব অনুমোদিত IP ব্যবহার করুন। CIDR উদাহরণ:

   ```text
   product:mysql net:203.0.113.0/24
   ```

3. কোনো ফলাফল এলে সেটিকে নিজের asset inventory ও cloud firewall/security group-এর সঙ্গে মিলিয়ে দেখুন। ফলাফল না এলেও এটিকে “নিরাপদ” হওয়ার প্রমাণ ধরবেন না—Shodan-এর কভারেজ ও আপডেট তাৎক্ষণিক বা সম্পূর্ণ নয়।
4. অনিচ্ছাকৃত public exposure নিশ্চিত হলে inbound `3306/tcp` ইন্টারনেট থেকে বন্ধ করুন। প্রয়োজন হলে কেবল নির্দিষ্ট application subnet, VPN বা bastion host-কে অনুমতি দিন।
5. MySQL-কে private network-এ রাখুন, least-privilege account ব্যবহার করুন, patch/update করুন, এবং লগ ও alert পর্যবেক্ষণ করুন। পরিবর্তনের পর নিজের অনুমোদিত scanner বা cloud configuration দিয়ে পুনরায় যাচাই করুন।

## বাস্তব পেনিট্রেশন টেস্ট উদাহরণ

ক্লায়েন্টের লিখিত অনুমতিতে নির্দিষ্ট public IP range মূল্যায়নের scope-এ আছে। পরীক্ষক প্রথমে Shodan-এ scope সীমাবদ্ধ করে সম্ভাব্য MySQL exposure শনাক্ত করেন:

```text
product:mysql net:198.51.100.0/24
```

`198.51.100.0/24`-ও ডকুমেন্টেশনের জন্য সংরক্ষিত উদাহরণ range। বাস্তব পরীক্ষায় শুধু অনুমতিপত্রে থাকা range ব্যবহার করুন। এরপর পরীক্ষক:

- ফলাফলের IP/port ক্লায়েন্টের অনুমোদিত scope ও asset owner দিয়ে নিশ্চিত করেন;
- banner/version তথ্যকে সম্ভাব্য lead হিসেবে নথিবদ্ধ করেন, নিশ্চিত vulnerability হিসেবে নয়;
- ক্লায়েন্ট-অনুমোদিত পদ্ধতি ও সময়সীমার মধ্যে নিরাপদ যাচাই করেন;
- কোনো credential guess, exploit, data access, বা পরিবর্তন করার আগে আলাদা স্পষ্ট অনুমতি নিশ্চিত করেন;
- প্রমাণে সংবেদনশীল ডেটা না রেখে ঝুঁকি, প্রভাব, সময়, এবং সমাধানের সুপারিশ রিপোর্ট করেন।

Shodan-এ সার্চ করা নিজে কোনো vulnerability পরীক্ষা নয়। Banner/version পুরোনো, ভুল বা spoof করা হতে পারে; দুর্বলতা যাচাই করতে vendor advisory, asset owner এবং অনুমোদিত পরীক্ষার পদ্ধতি মিলিয়ে দেখতে হবে।

## Shodan CLI (ঐচ্ছিক)

Shodan CLI ইনস্টল করে API key দিয়ে configure করার পর:

```powershell
shodan init YOUR_API_KEY
shodan search "product:mysql port:3306 net:203.0.113.10"
```

`YOUR_API_KEY` নিজের key দিয়ে প্রতিস্থাপন করুন এবং key-টি public repository, shell transcript বা README-তে রাখবেন না। API/CLI-তে query credit প্রযোজ্য হতে পারে; আপনার account-এর বর্তমান plan ও credit usage Shodan-এ যাচাই করুন।

## কীভাবে প্রতিরোধ করবেন

- MySQL-কে সরাসরি public internet-এ প্রকাশ করবেন না।
- Cloud firewall/security group এবং host firewall-এ `3306/tcp`-এর inbound access সীমিত করুন।
- Remote administration-এর জন্য VPN/bastion এবং private networking ব্যবহার করুন।
- শক্তিশালী authentication, least privilege, নিয়মিত patching এবং TLS চালু রাখুন।
- Asset inventory, cloud configuration monitoring এবং exposure alert নিয়মিত পর্যালোচনা করুন।
- Shodan-এ ফলাফল না পাওয়া মানেই সার্ভার অদৃশ্য বা নিরাপদ—এমন নয়।

## রেফারেন্স

- [Shodan Search Query Fundamentals](https://help.shodan.io/the-basics/search-query-fundamentals) — banner ও query syntax-এর ধারণা।
- [Shodan API Documentation](https://developer.shodan.io/api) — Search API এবং query parameter।
- [Shodan Credits Explained](https://help.shodan.io/the-basics/credit-types-explained) — query/scan credit-এর ব্যাখ্যা।

