# Build A Pallet page – WordPress mein kaise lagayein

1. WordPress Admin → **Pages → Add New** (ya "Build A Pallet" page edit karein).
2. Title: `Build Your Custom Pallet`.
3. **+** → **Custom HTML** block add karein (Avada Builder ho to *Code Block* element).
4. `pallet-builder.html` ki **poori file** copy karke us block mein paste karein → **Publish**.
5. Page kholen, 1–2 products pallet mein daal kar **ek test order** bhejein aur check karein ke email aaya.

## Order kaise jata hai
"Request Quote & Order" button website ke pehle se lage **Request a Quote** form (Contact Form 7, ID 4736) se hi
email bhejta hai — wohi email, wohi reCAPTCHA. Pallet ki list *Message* field mein jaati hai.

## Settings (file ke `<script>` ke shuru mein)
- `cf7FormId` – agar form ka ID badle.
- `IMG.groups` / `IMG.items` – product photos. Naya photo: Media → Add New → "File URL" copy karke yahan paste karein.
- Product add/remove: `CATALOG` list mein `["Product Name","4oz, 6oz"]` line add/remove karein.

## Photos (fast loading)
Product photos compressed WebP ban kar file ke andar hi lagi hain (`PHOTOS` list) – kul ~450 KB,
pehle ~30 MB thin. Koi upload nahi karna. Compressed copies `product-images/` folder mein bhi hain.
Nayi photo: Media → Add New → "File URL" copy karke `IMG.groups` / `IMG.items` mein paste karein.

## Sticky header
Search bar aur "Your Pallet" box khud hi theme ke sticky header ke neeche set ho jaate hain – koi setting nahi chahiye.
