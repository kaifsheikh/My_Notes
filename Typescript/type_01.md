# **1. What is TypeScript?**

1. **TypeScript ek programming language hai jo JavaScript ka superset hai**, jise Microsoft ne develop kiya hai.

2. JavaScript mein tum variables ko kisi bhi type ki value de sakte ho. lakin TypeScript mein tum define kar sakte hai ke kis variable mein kis type ki value honi chahiye.

---

## **Open project folder**

## **package.json create karo**

write in Terminal:

```bash
npm init -y
```

Isse tumhare folder mein `package.json` file create hogi.

## **TypeScript locally install karo**

Ab ye command run karo:

```bash
npm install -D typescript
```

Yahan:

- `npm install` = Package install karna.
- `-D` = Development dependency.
- `typescript` = TypeScript package.

## **Step 4. Check karo installation hui ya nahi**

```bash
npx tsc --version
```

Version show ho gaya toh successful!

## **Step 5. Folder structure dekho**

Ab tumhara folder kuch aisa hoga:

**typescript-practice**

node_modules

package.json

package-lock.json

## **TypeScript file create karo**

VS Code mein `app.ts` file banao.

```typescript
let username: string = "Kaif";
let age: number = 22;

console.log(username);
console.log(age);
```

## **Step 7. TypeScript compile karo**

Terminal mein:

```bash
npx tsc app.ts
```

Ye `app.js` generate karega.

Ab run karo:

```bash
node app.js
```

Output:

```plaintext
Kaif
22
```

---

Bohat achhe questions hain. Ye 3 cheezein samajh lo, phir TypeScript ka workflow clear ho jayega.

## **1. Kya&#x20;**`app.ts`**&#x20;sirf ek dafa run karni hai?**

Nahi! Jab bhi tum `app.ts` mein code change karoge aur us change ko JavaScript mein convert karna hoga, tumhein dobara compile karna padega.

Example:

Pehli baar `app.ts`:

```typescript
let username: string = "Kaif";

console.log(username);
```

Compile karo:

```bash
npx tsc app.ts
```

`app.js` generate hogi. Ab run karo:

```bash
node app.js
```

Output:

```plaintext
Kaif
```

Ab `app.ts` mein change karo:

```typescript
let username: string = "Ahmed";

console.log(username);
```

Dobara compile aur run karo:

```bash
npx tsc app.ts
node app.js
```

Output:

```plaintext
Ahmed
```

**Yaani har new change ke baad compile karna hota hai, agar updated JavaScript output chahiye.**

## **2. Kya mujhe baar-baar manually compile karna padega?**

Zaroori nahi! TypeScript mein ek feature hai `watch mode`.

Is command ko use karo:

```bash
npx tsc app.ts --watch
```

Automatic compilation

Ab kya hoga?

- Tum `app.ts` mein code change karoge.
- File save karoge.
- TypeScript automatically `app.js` update kar dega.
- Tumhein manually compile command dobara nahi likhni padegi.

Lekin yaad rakho: **Watch mode sirf compile karta hai, Node.js mein program automatically run nahi karta.**

## **3.&#x20;**`app.js`**&#x20;khud kyun create hui?**

Ye sabse important concept hai.

Tumne TypeScript mein code likha:

`app.ts`

Lekin browser aur Node.js normally JavaScript execute karte hain, TypeScript nahi.

Isliye TypeScript Compiler tumhare TypeScript code ko JavaScript mein convert karta hai.

**app.ts**

Tumhara original TypeScript code

**npx tsc app.ts**

**app.js**

JavaScript mein converted code

**node app.js**

**Output**

Program executed

### **Ek important difference dekho**

`app.ts`:

```typescript
let age: number = 22;
console.log(age);
```

`app.js`:

```javascript
let age = 22;
console.log(age);
```

Notice kiya?

JavaScript file mein `: number` remove ho gaya.

Kyunke `: number` TypeScript ka type annotation hai. JavaScript ko iski zaroorat nahi hoti.

## **4. Ab ek useful trick seekho**

Agar tum chahte ho ke `app.js` tumhare project ke root folder mein create na ho, balki separate `dist` folder mein ho, toh command use kar sakte ho:

```bash
npx tsc app.ts --outDir dist
```

Isse structure aisa hoga:

```plaintext
typescript-practice/
│
├── app.ts
├── package.json
├── node_modules/
│
└── dist/
    └── app.js
```

## **Meri recommendation**

Abhi ye 2 commands yaad rakho:

| Command                  | Purpose               |
| ------------------------ | --------------------- |
| `npx tsc app.ts`         | TypeScript compile    |
| `npx tsc app.ts --watch` | Automatic compilation |

**Ek baat yaad rakhna:** `app.ts` tumhari original file hai. `app.js` compiled output hai. Normally tum TypeScript file edit karoge, generated JavaScript file nahi.

Agla step hum `tsconfig.json` seekh sakte hain, jisse poore project ka TypeScript configuration ek jagah manage hota hai.