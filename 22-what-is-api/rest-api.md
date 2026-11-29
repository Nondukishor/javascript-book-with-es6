# রেস্ট এপি আই (REST API)

REST (Representational State Transfer) একটি আর্কিটেকচারাল স্টাইল। REST API-তে ডেটা বা ধারণাকে resource হিসেবে ধরা হয়। একটি বইয়ের তালিকার URL হতে পারে `/books`, আর একটি বইয়ের URL হতে পারে `/books/7`। ক্লায়েন্ট সাধারণত JSON আকারে resource-এর প্রতিনিধিত্ব পায়।

| অনুরোধ | সম্ভাব্য কাজ | সফল স্ট্যাটাসের উদাহরণ |
| --- | --- | --- |
| `GET /books` | বইয়ের তালিকা পড়া | `200 OK` |
| `POST /books` | বই যোগ করা | `201 Created` |
| `PATCH /books/7` | বইয়ের কিছু তথ্য বদলানো | `200 OK` |
| `DELETE /books/7` | বই সরানো | `204 No Content` |

REST-এর stateless নিয়ম অনুযায়ী প্রতিটি অনুরোধ বোঝার জন্য প্রয়োজনীয় তথ্য সেই অনুরোধেই থাকে। যেমন, প্রমাণীকরণ দরকার হলে ক্লায়েন্ট প্রতিটি প্রযোজ্য অনুরোধে তার প্রমাণীকরণ তথ্য পাঠায়। বইটি না পেলে সার্ভার `404` ফেরাতে পারে। API-এর নথি থেকে সঠিক URL, পদ্ধতি ও ডেটার গঠন জেনে নিন।

```javascript
async function getBook(id) {
  const response = await fetch(`/books/${encodeURIComponent(id)}`);
  if (!response.ok) {
    throw new Error(`বই আনা যায়নি (HTTP ${response.status})`);
  }
  return response.json();
}
```

এটি একই origin-এ `/books/:id` চালু আছে ধরে লেখা। সফল `204 No Content` রেসপন্সের বডি থাকে না, তাই তেমন রেসপন্সে `response.json()` ব্যবহার করবেন না।

**অনুশীলন।** টেবিলটি দেখে বইয়ের শুধু শিরোনাম বদলানোর অনুরোধে URL, method এবং JSON body কী হতে পারে, লিখে দেখুন।
