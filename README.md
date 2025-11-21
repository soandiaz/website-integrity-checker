# Website Scanner — Broken Links, Images & Spell Checker

This project is a **Python-based website Scanner** that scans an entire website and automatically detects:

* ⛓️‍💥 **Broken Links**
* 🖼️ **Broken Images**
* ✍️ **Misspelled Words** across all pages
* ✌️ **Suggesions for Misspelled Words** across all misspelled words


It recursively visits each page within the same domain and collects errors for reporting.

---

## 🚀 Features

### ✔️ 1. Broken Link Detection

The script checks every `<a>` tag:

* Internal links → crawled recursively
* External links → checked for status code
* Any links returning non-200 responses are added to the **broken_links** list

### ✔️ 2. Broken Image Detection

All `<img src="">` tags are validated:

* If an image URL returns non-200 status
* Or fails to load
  → it is added to the **broken_images** dictionary

### ✔️ 3. Spell Checking

Uses **pyspellchecker** to analyze text extracted from each page:

* Extracts all words using regex
* Detects misspelled words
* Detects Suggestions for misspelled words
* Stores them per URL


### ✔️ 4. Recursive Crawler

Automatically scans internal links using a depth-first approach.

---

## 📦 Requirements

Install required libraries:

```bash
pip install requests beautifulsoup4 pyspellchecker
```

---

## 📁 Project Files

```
website-scanner/
│──HTML
    │──about.html
    │──contact.html
    │──contact_2ndpage.html
    │──index.html
    │──page_inside_contact2ndpage.html
│── main.ipynb  
│── README.md        
```

---

## 🧠 How It Works

### Core Data Structures

* `visited` → keeps track of visited pages
* `broken_links` → list of non-working URLs
* `broken_images` → dict storing broken images per page
* `misspelled_words` → dict storing incorrect spellings and the suggestions per page

### Main Flow

1. Start with a base URL
2. Fetch page
3. Extract:

   * Images → check each
   * Links → validate & follow internal ones
   * Text → perform spell check
4. Repeat for internal links
5. Return results

---

## ▶️ Usage

Update your script call like:

```python
broken_images, broken_links = website_scanner("https://example.com")
```

After execution:

* `broken_links` → list of broken links
* `broken_images` → dictionary of pages & broken images
* `misspelled_words` → dictionary of pages & wrong words

---

## 📝 Example Output

```text


 Visiting : http://127.0.0.1:8000

 Visiting : http://127.0.0.1:8000/about.html

 Skipping external link: https://www.google.com/

 Visiting : http://127.0.0.1:8000/index.html

 Visiting : http://127.0.0.1:8000/contact.html

 Visiting : http://127.0.0.1:8000/contact_2ndpage.html

 Visiting : http://127.0.0.1:8000/page_inside_contact2ndpage.html

 Visiting : http://127.0.0.1:8000/nonexistent.html
There are total  4  broken links found.
 Linkes given below:-
1 https://example.com/broken
2 https://sssapple.com/
3 https://sssapple2.com/
4 http://127.0.0.1:8000/nonexistent.html
Inside the page http://127.0.0.1:8000/index.html there are 2 broken Images.
 Images given below:-
1 http://127.0.0.1:8000/img/logo.png
2 http://127.0.0.1:8000/img/broken.png
Inside the page http://127.0.0.1:8000/contact.html there is 1 broken Image.
 Image given below:-
1 http://127.0.0.1:8000/img/logo.png
Inside the page http://127.0.0.1:8000/page_inside_contact2ndpage.html there is 1 broken Image.
 Image given below:-
1 http://127.0.0.1:8000/img/img/unknown
Inside the page http://127.0.0.1:8000/about.html there are 5 miss misspelled Words.
 Words given below:
missspelled -> {'misspelled'}
recieve -> {'relieve', 'receive'}
adress -> {'address', 'dress'}
cheking -> {'chekiang', 'chewing', 'cheeking', 'checking', 'choking'}
enviroment -> {'environment'}
Inside the page http://127.0.0.1:8000/index.html there are 5 miss misspelled Words.
 Words given below:
contians -> {'contains'}
linx -> {'lind', 'lino', 'lint', 'lynx', 'lina', 'jinx', 'minx', 'lin', 'linux', 'line', 'liny', 'linz', 'link', 'linn'}
errores -> {"error's", 'errors'}
simpel -> {'simple', 'impel', 'simper'}
crawller -> {'crawler', 'crawlier'}
Inside the page http://127.0.0.1:8000/contact.html there are 3 miss misspelled Words.
 Words given below:
responde -> {'responder', 'responded', 'response', 'responds', 'respond'}
contatc -> {'contact'}
mesage -> {'message', 'metage', 'menage'}


```

---

## 🔍 Functions Overview

### `is_external(base, link)`

Checks if a link belongs to a different domain.

### `extract_words(text)`

Extracts clean alphabetic words from HTML text content.

### `website_scanner(url)`

The main recursive scanning function.

---

## 📌 Notes

* The script ignores `mailto:`, `javascript:`, `tel:`, `#` links
* Prevents infinite loops using a `visited` set

---




