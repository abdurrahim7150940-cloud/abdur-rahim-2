DUET Prep App - GitHub Pages দিয়ে ফোনের অ্যাপ বানানো

এই ফোল্ডারের ফাইল: index.html (পুরো অ্যাপ), manifest.json, sw.js (অফলাইনের জন্য), icon-*.png (DUET লোগো), .nojekyll

ধাপ ১: GitHub অ্যাকাউন্ট খুলুন (github.com, ফ্রি)।
ধাপ ২: New repository > নাম duet-prep > Public > Create repository।
ধাপ ৩: "uploading an existing file" লিংকে চাপুন। এই ফোল্ডারের সব ফাইল (zip খুলে) টেনে ছাড়ুন > Commit changes।
  সতর্কতা: ব্রাউজার দিয়ে একটা ফাইল সর্বোচ্চ 25 MB তোলা যায়। index.html এখন প্রায় 21 MB, তাই চলবে। আরও ভিডিও ঢোকালে বড় হলে GitHub Desktop বা git দিয়ে তুলতে হবে (সীমা 100 MB)।
ধাপ ৪: Settings > Pages > Source: Deploy from a branch > Branch: main, folder: / (root) > Save।
ধাপ ৫: 1-2 মিনিট পর লিংক পাবেন: https://আপনার-ইউজারনেম.github.io/duet-prep/
ধাপ ৬: ফোনের Chrome এ লিংক খুলে একবার পুরো লোড হতে দিন (ইন্টারনেট লাগবে)। তারপর মেনু (৩ ডট) > Install app / Add to Home screen। iPhone এ Safari > Share > Add to Home Screen।
ধাপ ৭: এরপর হোম স্ক্রিনের DUET আইকনে চাপলেই অ্যাপ খুলবে, ইন্টারনেট ছাড়াও চলবে।

আপডেট করতে: repository তে index.html আবার আপলোড করুন (Add file > Upload files, একই নাম)। তারপর sw.js এর প্রথম লাইনে duet-v2 কে duet-v3 করুন, নইলে ফোনে পুরোনো সংস্করণ থাকতে পারে।

Play Store/APK লাগলে: pwabuilder.com এ আপনার GitHub Pages লিংক দিলে Android APK বানানো যায়।

মনে রাখবেন: নিজের আপলোড করা ভিডিও, ফ্ল্যাশকার্ডের অগ্রগতি ও মোড সেই ফোনের ব্রাউজারেই সেভ থাকে, GitHub এ যায় না। ফোন বদলালে নতুন ফোনে আবার তুলতে হবে।
