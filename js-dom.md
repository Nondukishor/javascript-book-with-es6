---
description: >-
  সতর্ক বার্তাঃ কেউ যদি বইটির কোন অংশ খারাপ উদ্দেশ্যে বা বাণিজ্যিক উদ্দেশ্য
  ব্যবহার  করে তাহলে কপিরাইট আইন অন্তর্ভুক্ত সকল প্রকার প্রক্রিয়া অনুসরণ করতে
  বাধ্য থাকব।
---

# জে এস ডোম(JS DOM)

ডোম এর পুরো অর্থ হলো Document Object Model। ব্রাঊজার যখন লোড হয় সাথে এই ডোম ক্রিয়েট হয় । এইটি মূলত একটি ট্রী যেখানে আমরা চাইলে জাস্ক্রিপ্ট দিয়ে নতুন ডোম বানাতে পারি অথবা ডোম এ পরিবর্তন করে ফেলতে পারি। অথবা চাইলে সিএসএস যুক্ত করতে পারি। ওয়েভ সাইটকে আরো বেশি আকর্ষনীয় করে তুলতে পারি।&#x20;

<figure><img src=".gitbook/assets/image (12).png" alt=""><figcaption><p>image ref: <a href="https://www.w3schools.com/js/pic_htmltree.gif">https://www.w3schools.com/js/pic_htmltree.gif</a></p></figcaption></figure>

## এলিমেন্ট খোঁজা ও বদলানো

DOM গাছের প্রতিটি HTML এলিমেন্টকে একটি অবজেক্ট হিসেবে পাওয়া যায়। `document.querySelector()` একটি CSS selector নিয়ে প্রথম মিলে যাওয়া এলিমেন্ট ফেরত দেয়। কিছু না মিললে পাওয়া যায় `null`। সবগুলো মিল পেতে `document.querySelectorAll()` ব্যবহার করুন।

নিচের কোডটি একটি HTML ফাইলে রেখে ব্রাউজারে খুলুন। বোতামে ক্লিক করলে তালিকায় নতুন আইটেম যোগ হবে।

```html
<button id="add" type="button">আইটেম যোগ করুন</button>
<ul id="topics"></ul>

<script>
  const button = document.querySelector("#add");
  const topics = document.querySelector("#topics");

  button.addEventListener("click", () => {
    const item = document.createElement("li");
    item.textContent = `বিষয় ${topics.children.length + 1}`;
    topics.append(item);
  });
</script>
```

`createElement()` নতুন এলিমেন্ট বানায়, `textContent` তার লেখা বসায়, আর `append()` সেটিকে তালিকার শেষে জুড়ে দেয়। ব্যবহারকারীর লেখা দেখানোর সময় `textContent` ব্যবহার করলে ব্রাউজার সেটিকে সাধারণ টেক্সট হিসেবে দেখায়। `innerHTML` দিলে ব্রাউজার লেখাটিকে HTML হিসেবে ব্যাখ্যা করে।

স্ক্রিপ্টটি বোতাম ও তালিকার পরে রাখা হয়েছে, যাতে খোঁজার সময় এলিমেন্টগুলো তৈরি হয়ে যায়। বাইরের JavaScript ফাইল `<head>` থেকে লোড করলে `defer` ব্যবহার করতে পারেন।

**অনুশীলন।** আরেকটি বোতাম বানান। সেটিতে ক্লিক করলে `topics.lastElementChild` থাকলে `remove()` দিয়ে শেষ আইটেমটি সরান। খালি তালিকাতেও বোতামটি পরীক্ষা করুন।

## ক্লিক থেকে নতুন এলিমেন্ট

```mermaid
flowchart TD
    Click["পাঠক বোতামে ক্লিক করেন"] --> Handler["click ইভেন্ট হ্যান্ডলার চলে"]
    Handler --> Create["createElement দিয়ে li তৈরি"]
    Create --> Text["textContent দিয়ে নাম বসে"]
    Text --> Append["append দিয়ে li তালিকায় যোগ হয়"]
    Append --> Page["পেজে নতুন আইটেম দেখা যায়"]
```

তৈরি করার পর `li`-টি তখনও পেজের তালিকায় থাকে না। আগে তার লেখা বসে, তারপর `append()` দিয়ে DOM গাছের অংশ হয়। হ্যান্ডলার প্রতিবার চাললে একটি আলাদা `li` তৈরি হয়।

### বাড়ির কাজ

আগের উদাহরণ থেকে একটি বাজারের তালিকা বানান। ইনপুট খালি বা শুধু স্পেস হলে তালিকায় যোগ করবেন না। প্রতিটি নতুন আইটেমের পাশে সরানোর বোতাম দিন এবং সরানোর পর মোট আইটেমের সংখ্যা হালনাগাদ করুন। `<b>চাল</b>` ইনপুটে লেখাটি কীভাবে দেখা যায় তা পরীক্ষা করুন।
