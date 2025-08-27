
# 📘 Postman Setup & Run Guide

## 🚀 1. Install Postman
- Download and install Postman: (https://www.postman.com/downloads/)  
- Or use the [Postman Web App](https://web.postman.co/).

---

## 📂 2. Import Collection
1. Open Postman  
2. Click **Import** (top-left corner)  
3. Select **File** and choose the collection JSON (e.g., `Opizzi.postman_collection.json`)  
4. The collection will appear in your **Collections** tab.

---

## ▶️ 3. Run Collection in Postman
1. Select your collection in the left panel  
2. Click **Run collection** (Runner)  
3. Configure number of iterations, data file (if using data-driven tests)  
4. Click **Run** → Postman will execute all requests + tests.

---

## 🖥️ 4. Install Newman (CLI Runner)
Newman lets you run Postman collections from the terminal.  

```bash
npm install -g newman
```

Check version:
```bash
newman --version
```

---

## ▶️ 5. Run Collection with Newman
Run collection JSON:
```bash
newman run Opizzi.postman_collection.json
```

Run with environment:
```bash
newman run Opizzi.postman_collection.json -e environment.json
```

Export HTML report (with `newman-reporter-htmlextra`):
```bash
npm install -g newman-reporter-htmlextra
newman run Opizzi.postman_collection.json -r htmlextra
```
