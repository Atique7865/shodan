# বাস্তব জীবনে Shodan ব্যবহার: অনুমোদিত সম্পদের উদাহরণ

এই গাইডে MySQL ছাড়াও বিভিন্ন বাস্তব কাজের উদাহরণ আছে—নিজের প্রতিষ্ঠানের attack surface inventory, ভুল public exposure খোঁজা, vendor/device exposure পর্যালোচনা, এবং incident triage। Shodan-এর তথ্যকে প্রাথমিক সূত্র হিসেবে ধরুন: banner পুরোনো বা অসম্পূর্ণ হতে পারে, আর কোনো ফলাফল দেখলেই সেই সিস্টেমে আপনার অনুমতি আছে বোঝায় না। শুধু নিজের সম্পদ বা লিখিত অনুমোদিত scope-এ কাজ করুন।

## Query-র সাধারণ কাঠামো

Shodan-এর ওয়েব Search-এ query লিখুন। প্রয়োজনমতো service বা keyword-এর সঙ্গে filter যোগ করুন:

```text
product:nginx port:443 net:203.0.113.0/24
```

এখানে `203.0.113.0/24` ডকুমেন্টেশনের জন্য সংরক্ষিত উদাহরণ range। বাস্তবে আপনার অনুমোদিত public IP/CIDR বসান। সাধারণত কাজে লাগে এমন filter:

| Filter | ব্যবহার |
|---|---|
| `port:443` | নির্দিষ্ট port-এ সীমাবদ্ধ করা |
| `product:nginx` | Shodan-এ শনাক্ত product দিয়ে খোঁজা |
| `org:"Example Ltd"` | organization তথ্য দিয়ে ফলাফল সংকুচিত করা; সবসময় নির্ভুল নয় |
| `net:203.0.113.0/24` | নির্দিষ্ট IP/CIDR-এ সীমাবদ্ধ করা |
| `country:BD` | দেশ অনুযায়ী ফলাফল দেখা; মালিকানা বোঝায় না |
| `hostname:example.com` | hostname-সম্পর্কিত banner খোঁজা |

Filter ও product শনাক্তকরণে Shodan-এর বর্তমান query documentation দেখুন। Search result আপনার asset inventory, DNS, cloud console, firewall ও service owner-এর সঙ্গে মিলিয়ে নিশ্চিত করুন।

## ১. নিজের ওয়েব সার্ভার ও TLS inventory

**কাজ:** পুরোনো web server, প্রত্যাশিত HTTPS listener, বা অসামঞ্জস্যপূর্ণ banner শনাক্ত করা।

```text
product:nginx port:443 net:203.0.113.0/24
product:Apache httpd port:443 net:203.0.113.0/24
ssl.cert.subject.cn:example.com
```

ফলাফল থেকে IP, port, দেখা product/banner এবং পর্যবেক্ষণের তারিখ নথিভুক্ত করুন। Version string-কে নিশ্চিত patch status ভাববেন না; server config/package manager এবং vendor advisory-তে যাচাই করুন। অপ্রত্যাশিত HTTP listener থাকলে reverse proxy, load balancer ও firewall config পরীক্ষা করুন।

## ২. Remote administration ও VPN gateway

**কাজ:** প্রতিষ্ঠানের remote access gateway inventory করা এবং অনুমোদিত gateway ছাড়া অন্য admin service internet-এ দেখা যাচ্ছে কি না পরীক্ষা করা।

```text
port:22 net:203.0.113.0/24
port:3389 net:203.0.113.0/24
port:1194 net:203.0.113.0/24
port:500 net:203.0.113.0/24
```

শুধু port দেখে service বা exposure-এর কারণ নিশ্চিত হয় না। IP-গুলো owner-সহ মিলিয়ে দেখুন। অপ্রয়োজনীয় SSH/RDP public access বন্ধ করে VPN, bastion, source-IP allowlist, MFA এবং logging ব্যবহার করুন। Shodan result-এ লগইন চেষ্টা, password guessing বা exploit চালাবেন না।

## ৩. Cloud asset inventory ও ভুল firewall rule

**কাজ:** AWS/Azure/GCP-তে থাকা public IP-গুলোতে প্রত্যাশিত service-ই আছে কি না দেখা।

```text
net:203.0.113.0/24
port:80,443 net:203.0.113.0/24
port:22,3389 net:203.0.113.0/24
```

Cloud console থেকে বর্তমান public IP তালিকা নিন এবং Shodan-এর ফলাফলের সঙ্গে তুলনা করুন। অচেনা IP হলে DNS, load balancer, NAT, পুরোনো VM বা hosting provider-এর তথ্য যাচাই করুন। Security group/firewall-এ প্রয়োজনীয় source ও port-ই রাখুন। Shodan-এ না পাওয়া কোনো IP-কে স্বয়ংক্রিয়ভাবে নিরাপদ ধরে নেবেন না।

## ৪. Database ও message broker exposure

**কাজ:** application data service ভুল করে internet-এ উন্মুক্ত হয়েছে কি না পরীক্ষা করা।

```text
product:mysql port:3306 net:203.0.113.0/24
product:PostgreSQL port:5432 net:203.0.113.0/24
product:MongoDB port:27017 net:203.0.113.0/24
port:6379 net:203.0.113.0/24
port:9092 net:203.0.113.0/24
```

শেষের উদাহরণগুলো Redis এবং Kafka-র মতো service-এর সম্ভাব্য port; port match মানেই product নিশ্চিত নয়। Asset owner ও cloud firewall দিয়ে যাচাই করুন। Public access অনিচ্ছাকৃত হলে internet ingress সরিয়ে private subnet/VPN-এ নিন, credential rotate করুন, access log দেখুন এবং প্রয়োজন হলে incident response চালু করুন। Banner দেখে database-এ সংযোগ বা ডেটা পড়ার চেষ্টা করবেন না।

## ৫. Router, firewall, NAS ও IoT inventory

**কাজ:** প্রতিষ্ঠানের network edge, NAS, camera বা IoT device-এ vendor/product banner অপ্রত্যাশিতভাবে public দেখা যাচ্ছে কি না খোঁজা।

```text
net:203.0.113.0/24 device:router
net:203.0.113.0/24 webcam
net:203.0.113.0/24 port:5000
net:203.0.113.0/24 port:7547
```

Device filter-এর নাম ও coverage পরিবর্তিত হতে পারে; Shodan-এর query reference দেখে নিন। ফলাফল সত্যি আপনার device কি না MAC/IP inventory, management console ও vendor তথ্য দিয়ে নিশ্চিত করুন। Default credential, firmware version, remote management এবং UPnP পরীক্ষা করুন; অপ্রয়োজনীয় WAN management বন্ধ করুন। অন্যের camera বা device-এ ঢোকা বা feed দেখা অননুমোদিত।

## ৬. Kubernetes, container registry ও developer tooling

**কাজ:** control plane বা build/deploy tooling public exposure পেয়েছে কি না নিজের range-এ যাচাই করা।

```text
port:6443 net:203.0.113.0/24
port:2375 net:203.0.113.0/24
port:8080 net:203.0.113.0/24
```

এগুলো সম্ভাব্য Kubernetes API, Docker API বা web console port-এর উদাহরণ—অন্যান্য service-ও থাকতে পারে। সুনির্দিষ্ট service নিশ্চিত করতে cloud inventory ও local configuration দেখুন। অপ্রত্যাশিত exposure হলে public listener বন্ধ করুন, control plane private করুন, credential/token rotate করুন এবং audit log পর্যালোচনা করুন।

## ৭. Email ও DNS infrastructure

**কাজ:** নিজের mail/DNS host inventory করা এবং প্রত্যাশিত service-গুলো আছে কি না দেখা।

```text
port:25 net:203.0.113.0/24
port:53 net:203.0.113.0/24
port:465,587 net:203.0.113.0/24
```

ফলাফল mail relay বা DNS server প্রমাণ করে না। Mail provider, DNS provider, MX/NS record এবং firewall policy মিলিয়ে দেখুন। Open relay বা DNS recursion আছে কি না Shodan banner থেকে সিদ্ধান্ত নেবেন না—নিজস্ব system-এ অনুমোদিত config check ও নিরাপদ পরীক্ষা ব্যবহার করুন।

## ৮. Certificate ও hostname দিয়ে asset খোঁজা

**কাজ:** পরিচিত domain/certificate-এর সঙ্গে সম্পর্কিত internet-facing host খুঁজে asset inventory-র ফাঁক ধরতে সহায়তা নেওয়া।

```text
hostname:example.com
ssl.cert.subject.cn:example.com
```

Subdomain, shared hosting, CDN এবং পুরোনো certificate-এর কারণে ফলাফল প্রত্যাশার চেয়ে বেশি বা কম হতে পারে। Certificate বা hostname একা ownership প্রমাণ করে না। DNS ও cloud account-এর authoritative record দিয়ে মিলিয়ে নিন।

## ৯. Incident response ও পরিবর্তনের পর যাচাই

**কাজ:** কোনো service ভুল করে public হয়েছিল—এমন alert পাওয়ার পর exposure-এর সূত্র সংগ্রহ করা, অথবা firewall পরিবর্তনের পরে Shodan-এ পুরোনো banner আছে কি না দেখা।

1. Alert-এর IP আপনার বর্তমান বা পূর্বের asset কি না inventory ও provider console-এ যাচাই করুন।
2. Banner-এর timestamp, port, product ও hostname নথিভুক্ত করুন।
3. Cloud audit log, firewall log, OS/service log এবং change history আলাদাভাবে পর্যালোচনা করুন।
4. জরুরি containment দরকার হলে নিজের control plane-এ ingress সীমিত করুন; credential বা key ঝুঁকিতে পড়লে rotate করুন।
5. Shodan-এর পুনরায় crawl-এর জন্য অপেক্ষা না করে নিজের অনুমোদিত scanner বা configuration review দিয়ে পরিবর্তন যাচাই করুন।

Shodan-এর পর্যবেক্ষণের সময় এবং আপনার পরিবর্তনের সময় আলাদা হতে পারে। পুরোনো result মানেই এখনও exposure আছে, বা result না থাকা মানেই exposure বন্ধ—কোনোটিই নিশ্চিত নয়।

## ১০. অনুমোদিত pentest বা external attack-surface review

**কাজ:** লিখিত scope-এ থাকা client IP range-এর সম্ভাব্য exposed service তালিকা করে owner-কে remediation জানানো।

```text
net:198.51.100.0/24
```

`198.51.100.0/24` সংরক্ষিত documentation range। বাস্তবে কেবল engagement-এর লিখিত scope ব্যবহার করুন। প্রতিটি finding-এ IP/port, observation date, banner evidence, asset owner confirmation, business impact ও remediation রাখুন। Banner-কে confirmed vulnerability হিসেবে রিপোর্ট করবেন না। Active scan, authentication, exploitation, data access বা configuration change-এর জন্য আলাদা অনুমতি ও নির্ধারিত rules of engagement অনুসরণ করুন।

## Shodan CLI: অনুমোদিত range-এ search

CLI ও API key configure করা থাকলে:

```powershell
shodan init YOUR_API_KEY
shodan search "product:nginx port:443 net:203.0.113.0/24"
```

`YOUR_API_KEY` নিজের key দিয়ে প্রতিস্থাপন করুন; key README, public repository বা shared terminal log-এ রাখবেন না। API credit ও CLI command account plan অনুযায়ী হতে পারে।

## নিয়মিত exposure review checklist

- Public IP/CIDR-র authoritative inventory রাখুন; cloud provider, ISP ও hosting provider-এর ownership যাচাই করুন।
- প্রত্যাশিত public service ও port-এর তালিকা করুন এবং অপ্রত্যাশিত ফলাফলের owner নির্ধারণ করুন।
- Database, admin console, orchestration API ও device management-কে private রাখুন বা কঠোরভাবে সীমিত করুন।
- Firewall/security group, MFA, patching, TLS, logging ও credential rotation নিয়মিত পর্যালোচনা করুন।
- Shodan result-কে lead হিসেবে নিন; configuration ও অনুমোদিত validation দিয়ে সিদ্ধান্ত নিশ্চিত করুন।
- Search result না থাকাকে নিরাপত্তার নিশ্চয়তা হিসেবে ব্যবহার করবেন না।

## References

- [Shodan Search Query Fundamentals](https://help.shodan.io/the-basics/search-query-fundamentals)
- [Shodan API Documentation](https://developer.shodan.io/api)
- [Shodan Credits Explained](https://help.shodan.io/the-basics/credit-types-explained)

---

### MySQL: DevOps ও অনুমোদিত নিরাপত্তা পরীক্ষা

এই নোটে Shodan Search Engine ব্যবহার করে ইন্টারনেটে দৃশ্যমান MySQL সার্ভিস খোঁজা, নিজের সম্পদের ঝুঁকি যাচাই, এবং পাওয়া তথ্য থেকে প্রতিরক্ষামূলক পদক্ষেপ নেওয়া দেখানো হয়েছে। সব উদাহরণ শুধুমাত্র নিজের বা লিখিত অনুমতিপ্রাপ্ত সিস্টেমে ব্যবহার করুন। Shodan-এর ফলাফল কোনো সার্ভারে প্রবেশের অনুমতি নয়।

### Shodan কী দেখায়?

Shodan ইন্টারনেট-সংযুক্ত সার্ভিস থেকে সংগৃহীত তথ্যকে **banner** হিসেবে দেখায়। তাই কোনো ফলাফল পুরোনো হতে পারে, তথ্য অসম্পূর্ণ হতে পারে, অথবা সেটি আপনার নিয়ন্ত্রণাধীন নাও হতে পারে। ফলাফলকে তদন্তের সূত্র হিসেবে ধরুন; নির্দিষ্ট সিস্টেমের বর্তমান অবস্থা নিজের ইনভেন্টরি, ক্লাউড কনসোল এবং অনুমোদিত নেটওয়ার্ক পরীক্ষার মাধ্যমে যাচাই করুন।

### ওয়েবসাইটে MySQL সার্চ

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

### বাস্তব DevOps উদাহরণ: নিজের MySQL ভুল করে পাবলিক হয়েছে কি না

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

### বাস্তব পেনিট্রেশন টেস্ট উদাহরণ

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

### Shodan CLI (ঐচ্ছিক)

Shodan CLI ইনস্টল করে API key দিয়ে configure করার পর:

```powershell
shodan init YOUR_API_KEY
shodan search "product:mysql port:3306 net:203.0.113.10"
```

`YOUR_API_KEY` নিজের key দিয়ে প্রতিস্থাপন করুন এবং key-টি public repository, shell transcript বা README-তে রাখবেন না। API/CLI-তে query credit প্রযোজ্য হতে পারে; আপনার account-এর বর্তমান plan ও credit usage Shodan-এ যাচাই করুন।

### কীভাবে প্রতিরোধ করবেন

- MySQL-কে সরাসরি public internet-এ প্রকাশ করবেন না।
- Cloud firewall/security group এবং host firewall-এ `3306/tcp`-এর inbound access সীমিত করুন।
- Remote administration-এর জন্য VPN/bastion এবং private networking ব্যবহার করুন।
- শক্তিশালী authentication, least privilege, নিয়মিত patching এবং TLS চালু রাখুন।
- Asset inventory, cloud configuration monitoring এবং exposure alert নিয়মিত পর্যালোচনা করুন।
- Shodan-এ ফলাফল না পাওয়া মানেই সার্ভার অদৃশ্য বা নিরাপদ—এমন নয়।

### রেফারেন্স

- [Shodan Search Query Fundamentals](https://help.shodan.io/the-basics/search-query-fundamentals) — banner ও query syntax-এর ধারণা।
- [Shodan API Documentation](https://developer.shodan.io/api) — Search API এবং query parameter।
- [Shodan Credits Explained](https://help.shodan.io/the-basics/credit-types-explained) — query/scan credit-এর ব্যাখ্যা।


