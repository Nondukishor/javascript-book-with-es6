# SOAP API

SOAP একটি মেসেজিং প্রোটোকল। এর বার্তা XML-এ লেখা হয়। অনেক সেবা HTTP-এর মাধ্যমে SOAP বার্তা নেয়। SOAP সেবার WSDL নথি থাকলে সেখানে কোন অপারেশন আছে, কী ধরনের ইনপুট লাগে ও কোথায় বার্তা পাঠাতে হবে তা জানা যায়।

ধরুন, একটি লাইব্রেরি সেবায় `GetBook` অপারেশন আছে। SOAP 1.2-এ একটি কাল্পনিক অনুরোধের বডি এমন হতে পারে।

```xml
<?xml version="1.0" encoding="UTF-8"?>
<soap:Envelope xmlns:soap="http://www.w3.org/2003/05/soap-envelope"
               xmlns:lib="https://example.org/library">
  <soap:Body>
    <lib:GetBook>
      <lib:BookId>7</lib:BookId>
    </lib:GetBook>
  </soap:Body>
</soap:Envelope>
```

`Envelope` পুরো বার্তা ধরে, `Body`-তে অপারেশন ও ইনপুট থাকে। প্রয়োজন হলে `Header`-এ মেটাডেটা থাকে। ভুল হলে সেবা `Body`-এর ভেতরে `Fault` পাঠাতে পারে। SOAP 1.2 বার্তা HTTP-তে পাঠালে সাধারণত `application/soap+xml` ব্যবহার হয়। SOAP সংস্করণ, namespace, action ও endpoint সেবার নথির সঙ্গে মিলিয়ে নিন।

**অনুশীলন।** অনুরোধে বইয়ের আইডি ৮ করুন। এরপর খুঁজে দেখুন অপারেশনের নাম ও SOAP envelope-এর namespace কোথায় আছে।
