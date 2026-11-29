---
description: >-
  সতর্ক বার্তাঃ কেউ যদি বইটির কোন অংশ খারাপ উদ্দেশ্যে বা বাণিজ্যিক উদ্দেশ্য
  ব্যবহার  করে তাহলে কপিরাইট আইন অন্তর্ভুক্ত সকল প্রকার প্রক্রিয়া অনুসরণ করতে
  বাধ্য থাকব।
---

# জে এস স্টাইল


JavaScript দিয়ে কোনো এলিমেন্টের স্টাইল বদলানো যায়। ধরুন, একটি বোতামে ক্লিক করলে একটি বার্তা দেখাতে চান। CSS-এ স্টাইল লিখে JavaScript দিয়ে ক্লাস যোগ বা বাদ দিলে একই স্টাইল একাধিক জায়গায় ব্যবহার করা যায়।

```html
<style>
  .is-hidden { display: none; }
  .notice { color: #14532d; background-color: #dcfce7; padding: 1rem; }
</style>

<button id="toggle" type="button" aria-controls="notice" aria-expanded="false">
  বার্তা দেখান
</button>
<p id="notice" class="notice is-hidden">আপনার কাজটি সম্পন্ন হয়েছে।</p>

<script>
  const button = document.querySelector("#toggle");
  const notice = document.querySelector("#notice");

  button.addEventListener("click", () => {
    const isHidden = notice.classList.toggle("is-hidden");
    button.textContent = isHidden ? "বার্তা দেখান" : "বার্তা লুকান";
    button.setAttribute("aria-expanded", String(!isHidden));
  });
</script>
```

`classList.add()` ক্লাস যোগ করে, `remove()` বাদ দেয়, আর `toggle()` ক্লাস থাকলে বাদ দেয় ও না থাকলে যোগ করে। `toggle()` শেষে ক্লাসটি আছে কি না, সেই বুলিয়ান মানও দেয়।

একটি মান সরাসরি নির্ধারণ করতে `notice.style.backgroundColor = "#fef3c7"` লিখতে পারেন। CSS-এর `background-color` JavaScript-এ `backgroundColor` হয়। `notice.style` শুধু inline স্টাইল দেখায়। CSS প্রয়োগের পর ব্রাউজারে কার্যকর মান জানতে `getComputedStyle(notice).backgroundColor` পড়ুন।

**অনুশীলন।** বার্তার জন্য দ্বিতীয় একটি CSS ক্লাস বানান এবং আরেকটি বোতাম দিয়ে সেটি চালু বা বন্ধ করুন।
