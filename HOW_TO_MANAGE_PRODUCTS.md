# 🛍️ Rang Banjara - Official Product Catalogue & Management Guide

Yeh guide batata hai ki aap apne real jewellery products kaise add ya manage kar sakte hain official client catalogue categories ke anusar.

---

## 💎 1. Official Categories & Styles (Client Breakdown)

Aapke store par yeh 4 main categories aur unke specific styles active hain:

### 1. **Earrings**
- **Styles:**
  - Party wear
  - Pearl
  - Kundan jhumka
  - Kashmiri jhumka
  - Chandbalis

### 2. **Bangles**
- **Styles:**
  - Kashmiri bangles
  - Glass bangles
  - Golden/Silver colour designed bangles

### 3. **Bracelets**
- **Styles:**
  - Minimalist anti-tarnish bracelets

### 4. **Pendants**
- **Styles:**
  - Regular pendants
  - Designed chains

---

## 🖥️ 2. Admin Portal se Product Add Karna (Sabse Aasan Tarika)

Bina kisi code ko chhue aap direct Admin Panel se product add/delete kar sakte hain:

1. **Admin Portal kholein:**
   - Link: `https://rangbanjara.com/admin.html`
   - Local Link: `http://localhost:8000/admin.html`
2. **Admin PIN Dalein:** `730347`
3. **Products Tab par click karein**
4. **"Add New Jewellery Item" form bharein:**
   - **Name:** Product ka naam (e.g. *Royal Kundan Pearl Jhumka*)
   - **Category:** Dropdown me se select karein (`Earrings`, `Bangles`, `Bracelets`, ya `Pendants`)
   - **Style / Specific Type:** Client style likhein (e.g. *Kundan jhumka*, *Glass bangles*, *Minimalist anti-tarnish*, *Designed chains*)
   - **Selling Price & MRP:** ₹ me price dalein
   - **Badge:** Tag select karein (*Best Seller*, *New Drop*, *Trending*, etc.)
   - **Photo:** Phone/computer se photo upload karein ya image URL dalein
   - **Description:** 1-2 line me craft aur material details
5. **"Add Product to Store" button dabayein.**
   - Item turant website ke catalogue aur filter options me live display ho jayega!

---

## 🛠️ 3. Code ke andar Default Catalogue (`index.html` & `admin.html`)

Agar aapko code ke andar se default products update karne ho:

```javascript
{
    id: 1,
    name: "Royal Kundan Pearl Jhumka",
    category: "Earrings",                        // "Earrings" | "Bangles" | "Bracelets" | "Pendants"
    style: "Kundan jhumka & Pearl",             // Style from client catalogue
    price: 2499,                                // Selling price (₹)
    originalPrice: 3499,                        // MRP (₹)
    badge: "Best Seller",                       // Badge
    image: "https://...",                       // Image URL or local path
    description: "Handcrafted traditional Kundan bell jhumkas with pearls."
}
```

> **Note:** Storefront aur Admin Portal dono synchronized hain. Admin panel se product add/delete karne par store automatically update hota hai.
