# ফর্ম এপি আই (Form API)


HTML ফর্মের ইনপুট যাচাই করতে ব্রাউজারের নিজস্ব ব্যবস্থা আছে। `required` দিয়ে বাধ্যতামূলক ইনপুট এবং `type="email"` দিয়ে ইমেইলের সাধারণ গঠন পরীক্ষা করা যায়। বৈধ ফর্ম জমা হলে `submit` ইভেন্ট আসে। তখন `FormData` দিয়ে ইনপুটের `name` ধরে মান পড়তে পারবেন।

```html
<form id="signup">
  <label>নাম <input name="name" required></label>
  <label>ইমেইল <input name="email" type="email" required></label>
  <button type="submit">জমা দিন</button>
</form>
<p id="result" role="status"></p>

<script>
  const form = document.querySelector("#signup");
  const result = document.querySelector("#result");

  form.addEventListener("submit", (event) => {
    event.preventDefault();
    const data = new FormData(form);
    result.textContent = `ধন্যবাদ, ${data.get("name")}!`;
  });
</script>
```

`preventDefault()` উদাহরণটিতে পেজ নেভিগেশন থামায়, তাই ফলটি একই পেজে দেখা যায়। `name` ছাড়া ইনপুট বা নিষ্ক্রিয় (disabled) ইনপুট `FormData`-তে আসে না। একই নামের একাধিক checkbox থেকে নির্বাচিত সব মান পেতে `data.getAll("topics")` ব্যবহার করুন।

সার্ভারে পাঠাতে `fetch(url, { method: "POST", body: data })` ব্যবহার করা যায়। এভাবে পাঠালে ব্রাউজার নিজে multipart `Content-Type` এবং boundary বসায়। সার্ভারেও ইনপুট যাচাই করুন, কারণ সরাসরি HTTP অনুরোধ পাঠিয়ে ব্রাউজারের যাচাই এড়িয়ে যাওয়া যায়।

**অনুশীলন।** একই `name="topics"` দিয়ে দুটি checkbox বানান। দুইটি বাছাই করলে `getAll()` কী ফেরত দেয় দেখুন।

## ফর্ম যাচাই থেকে ফল দেখানো

```mermaid
flowchart TD
    Start["ব্যবহারকারী ফর্ম জমা দেন"] --> Valid{"ব্রাউজারের যাচাই সফল?"}
    Valid -->|না| Feedback["ব্রাউজার অবৈধ ইনপুট দেখায়"]
    Valid -->|হ্যাঁ| Event["submit ইভেন্ট আসে"]
    Event --> Read["FormData দিয়ে নাম ধরে মান পড়ুন"]
    Read --> Result["ফলাফল দেখান"]
```

এই ফর্মে নাম বা ইমেইল খালি থাকলে ব্রাউজার সাধারণ জমাদান থামায়। তাই ওই চেষ্টায় `submit` হ্যান্ডলার চলে না। বৈধ ইনপুটে হ্যান্ডলার ডেটা পড়ে এবং একই পেজে ফল দেখায়। সার্ভারে পাঠানো ফর্মের ক্ষেত্রে সার্ভারে আলাদা যাচাইও দরকার।

### বাড়ির কাজ

ফর্মে `type="number"` দিয়ে বয়স যোগ করুন, যার সর্বনিম্ন ১৩ ও সর্বোচ্চ ১২০। ১২, ১৩ ও ১২১ দিয়ে ফল লিখুন। বৈধ জমার পর পেজে নাম ও বয়স দেখান। `FormData.get("age")` থেকে পাওয়া মানের ধরন `typeof` দিয়ে যাচাই করুন।
