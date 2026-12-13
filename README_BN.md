# WordStudio Pro — ফোনে DOCX সেভ সংস্করণ

এটি একটি browser-based Word-style document editor।

## নতুন ফোন সেভ সুবিধা
- **Save to phone**: DOCX ফাইল ফোনে সেভ করার চেষ্টা করে। Browser-এর File System Access API থাকলে ফোল্ডার ও ফাইলের নাম বেছে নেওয়া যায়।
- **Save As**: নতুন নাম/ফোল্ডারে DOCX সেভ করা যায় (সমর্থিত ব্রাউজারে)।
- যেসব Android browser সরাসরি ফাইল-হ্যান্ডেল API দেয় না, সেখানে DOCX স্বয়ংক্রিয়ভাবে Downloads-এ ডাউনলোড হবে।
- **Open** দিয়ে ফোন থেকে DOCX/HTML/TXT ফাইল বেছে নিয়ে খুলুন। DOCX পড়তে Mammoth লাইব্রেরি লাগে।
- ব্রাউজারের Local Storage-এ অটোসেভও থাকে; এটি DOCX ফাইলের বিকল্প নয়।

## চালানো
1. ZIP Extract করুন।
2. `index.html` Chrome বা অন্য আধুনিক browser-এ খুলুন; ভালো ফলের জন্য HTTPS hosting ব্যবহার করুন।
3. DOCX import/export-এর জন্য ইন্টারনেট চালু রাখুন (লাইব্রেরি CDN থেকে লোড হয়)।
4. লিখে **Save to phone** চাপুন। ফাইল না চাইলে Downloads ফোল্ডার দেখুন।

## গুরুত্বপূর্ণ সীমাবদ্ধতা
- এটি Microsoft Word-এর পূর্ণ বিকল্প বা হুবহু ক্লোন নয়। DOCX import/export-এ কিছু জটিল formatting, ছবি, header/footer, page layout বা advanced Word feature পুরোপুরি নাও থাকতে পারে।
- PDF কেবল Print/Export; PDF সম্পাদনা করা হয় না।
- Local Storage-এর কপি শুধু একই browser/device-এ থাকে এবং browser data মুছলে হারাতে পারে। গুরুত্বপূর্ণ কাজের জন্য DOCX ফাইল ফোনে সেভ রাখুন।
- Android browser-এর অনুমতি ও download আচরণ browser ভেদে আলাদা হতে পারে।
