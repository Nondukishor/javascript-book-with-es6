# এজ্যাক্স (Ajax)

এজ্যাক্স একজন ওয়েভ ডেভেলপার এর কাছে খুবই গুরুত্ব পুর্ণ একটি শব্দ। আর বর্তমানে এটি ছাড়া প্রায় চলে না ডেভেলপারদের । কারণ Ajax এর মাধমে একজন ডেভেলপার পারেন পেইজ রিলোড করা ছাড়া পেইজে ডাটা লোড করাতে , সার্ভার থেকে ডাটা রিড করতে, ওয়েভ সার্ভারে ডাটা পাঠাতে, বিভিন্ন ফর্মমেটে ডাটা রিড করতেও এটি সাহায্য করে থাকে। তাই বলতে গেলে আপনি যদি ওয়েভ ডেভেলপার হন তাহলে Ajax এর ব্যবহার আপনাকে কোন না কোন ভাবে করতেই হবে ।

আসেন তাহলে আমরা একটু উদাহরন এর মাধ্যমে দেখার চেষ্টা করে দেখি

```javascript
function readData(method,url) {
  const xhttp = new XMLHttpRequest();
  xhttp.onreadystatechange = function() {
    if (this.readyState == 4 && this.status == 200) {
     console.log(this.responseText);
    }
  };
  xhttp.open(method, url, true);
  xhttp.send();
}
```

এখানে যা ঘটেছে তা একটু বুঝে নেই ।

এখানে আমি যা করেছি তা হলো আমি একটা ফাংশন বানিয়েছি যেখানে আমি দুই টা প্যারামিটার পাস করেছি method \[GET,POST ...etc] ও url নামে । এর পর আমি xhttp নামে একটি অবজেক্ট বানিয়েছি । এরপর xhttp থেকে onreadystatechange নামে মেথডে কন্ডিশন চালিয়ে চেক করে নিলাম readyState 4 এবং status 200 কিনা যদি হয় তাহলে console.log() এই মেথড এর মাধ্যমে রেস্পন্স কে দেখানো হয়েছে তারপর xhttp থেকে open মেথড এ method,url ,true\[বিদ্রঃ true value টি async এর জন্য এটা false করে দিলে sync এর অনুসারে কাজ করে ] এর পর xhttp থেকে request send করা হয়েছে ।

## রেসপন্স নেওয়া ও ত্রুটি সামলানো

আগের উদাহরণে `readData("GET", "/data.json")` দিয়ে একই ওয়েবসাইটের JSON ফাইল চাইতে পারেন। AJAX-এর পুরো নাম Asynchronous JavaScript and XML। নামের মধ্যে XML থাকলেও JSON ও সাধারণ টেক্সটও পাঠানো যায়।

নিচের উদাহরণে `load` ইভেন্টে HTTP স্ট্যাটাস দেখা হচ্ছে। `error` ইভেন্ট নেটওয়ার্কজনিত ব্যর্থতা ধরবে। HTML ফাইল ও `data.json` একই ফোল্ডারে রেখে স্থানীয় HTTP সার্ভার দিয়ে চালান। JSON ফাইলে `{"message":"হ্যালো বাংলাদেশ"}` লিখে দেখতে পারেন।

```javascript
const request = new XMLHttpRequest();
request.open("GET", "./data.json");
request.responseType = "json";

request.addEventListener("load", () => {
  if (request.status < 200 || request.status >= 300) {
    console.error("HTTP ত্রুটি", request.status);
    return;
  }

  if (request.response === null) {
    console.error("প্রত্যাশিত JSON ডেটা পাওয়া যায়নি");
    return;
  }

  console.log(request.response);
});

request.addEventListener("error", () => {
  console.error("নেটওয়ার্ক অনুরোধ ব্যর্থ হয়েছে");
});

request.send();
```

ফাইলের নাম বদলে একটি ভুল URL দিয়ে দেখুন, কোন ত্রুটি বার্তা আসে। নতুন কোডে একই কাজ কীভাবে Promise দিয়ে করবেন, তা [Fetch অধ্যায়ে](fetch.md) দেখুন।
