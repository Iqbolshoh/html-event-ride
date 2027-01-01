# 🚕 HTML Event Ride

**EventRide** is a one-page **carpool planner for events**: create a trip to a concert, a match or a picnic, let your friends add their share of the taxi fare, and see at once who paid, who still owes and how much everybody saved. ✨ It has a light and a dark theme, a live stats badge in the header and a ready demo trip. The interface is in Uzbek (new Latin alphabet).

One `index.html` file with **HTML, Tailwind CSS (CDN) and vanilla JavaScript**. No build step, no backend: the data stays in your browser's `localStorage`. ⚡

<p align="left">
  <img src="https://img.shields.io/badge/HTML5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/Tailwind_CSS-%2306B6D4.svg?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS">
  <img src="https://img.shields.io/badge/JavaScript-%23F7DF1C.svg?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Font_Awesome-%23528DD7.svg?style=for-the-badge&logo=fontawesome&logoColor=white" alt="Font Awesome">
  <img src="https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge" alt="MIT License">
</p>

## 📚 Table of Contents

- [✨ Features](#-features)
- [📸 Screenshots](#-screenshots)
- [🧭 How to Use](#-how-to-use)
- [🧮 How the Split Works](#-how-the-split-works)
- [🚀 Getting Started](#-getting-started)
- [🎨 Customizing](#-customizing)
- [🗂 Structure](#-structure)
- [🛠 Tech Stack](#-tech-stack)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)
- [📬 Connect with Me](#-connect-with-me)

## ✨ Features

- 🗓 **Create an event** with a name, start and destination address, date, time, 2–20 seats and a taxi class: Econom (45,000 söm), Comfort+ (75,000 söm) or Business (120,000 söm).
- ✅ **Validation** with toast messages: empty fields, a seat count outside 2–20 and past dates are rejected.
- 🙋 **Join the trip:** every friend enters a name, a contribution and a payment method (Click, Payme or cash). The event card shows the expected share and a `2/4 qatnaşçi` counter.
- 📊 **Results page** with the taxi price, number of riders, the collected total and the fair share per person, plus a table of riders with a *Tölangan* (paid) or *Qisman* (partial) status.
- 💸 **Savings message:** a red warning shows how much is still missing; once the fare is covered it shows how much each rider saved and any extra money collected.
- 🎬 **Demo trip:** *Demo köriş* loads a ready four-person Comfort+ trip and opens its results.
- 📈 **Live header badges** for the rider count and the percent of the fare collected.
- 🌓 **Light and dark theme** with a sun/moon toggle, remembered between visits.
- 💾 **Saved in the browser:** the event and riders survive a page reload; *Yangi tadbir* clears everything after a confirmation.
- 📩 **Contact page** with real phone and email links and a validated message form (front-end only, nothing is sent).
- 🔒 **Safe rendering:** names and addresses are HTML-escaped, so typed markup is shown as text and never runs.
- 📱 **Responsive** from 390 px phones (swipeable tab bar) to wide desktops.

## 📸 Screenshots

> The screenshots show the Uzbek interface. Sample names, amounts and dates are demo data.

### 🏠 Home

| Light | Dark |
| :---: | :---: |
| ![Home page](./screenshots/home.webp) | ![Home page in dark mode](./screenshots/dark-home.webp) |

<details>
<summary>Show the full home page</summary>

![Full home page](./screenshots/home-full.webp)

</details>

### 🗓 Create an event

| Empty form | Validation error | Filled in | Dark |
| :---: | :---: | :---: | :---: |
| ![Create event form](./screenshots/create.webp) | ![Empty fields error](./screenshots/create-error.webp) | ![Filled form](./screenshots/create-filled.webp) | ![Create event in dark mode](./screenshots/dark-create.webp) |

### 🙋 Join the trip

| Event created | Rider added |
| :---: | :---: |
| ![Join page after creating the event](./screenshots/join-created.webp) | ![A rider was added](./screenshots/join-added.webp) |

### 📊 Results

| Money still missing | Fare covered (demo) | Dark |
| :---: | :---: | :---: |
| ![Results with a deficit](./screenshots/results-partial.webp) | ![Results of the demo trip](./screenshots/results-demo.webp) | ![Results in dark mode](./screenshots/dark-results.webp) |

### ℹ️ How it works, about and contact

| How it works | About |
| :---: | :---: |
| ![How it works](./screenshots/how-it-works.webp) | ![About the project](./screenshots/about.webp) |

| Contact | Validation error | Message sent | Footer |
| :---: | :---: | :---: | :---: |
| ![Contact page](./screenshots/contact.webp) | ![Contact form error](./screenshots/contact-error.webp) | ![Contact form sent](./screenshots/contact-sent.webp) | ![Footer](./screenshots/footer.webp) |

### 📱 Tablet and mobile

| Tablet |
| :---: |
| ![Tablet home](./screenshots/tablet-home.webp) |

| Home | Create | Error | Event created | Rider added |
| :---: | :---: | :---: | :---: | :---: |
| ![Mobile home](./screenshots/mobile-home.webp) | ![Mobile create](./screenshots/mobile-create.webp) | ![Mobile create error](./screenshots/mobile-create-error.webp) | ![Mobile join](./screenshots/mobile-join-created.webp) | ![Mobile rider added](./screenshots/mobile-join-added.webp) |

| Results (missing) | Results (demo) | How it works | About | Footer |
| :---: | :---: | :---: | :---: | :---: |
| ![Mobile results with a deficit](./screenshots/mobile-results-partial.webp) | ![Mobile demo results](./screenshots/mobile-results-demo.webp) | ![Mobile how it works](./screenshots/mobile-how-it-works.webp) | ![Mobile about](./screenshots/mobile-about.webp) | ![Mobile footer](./screenshots/mobile-footer.webp) |

| Contact | Contact error | Message sent | Dark home | Dark results | Dark create |
| :---: | :---: | :---: | :---: | :---: | :---: |
| ![Mobile contact](./screenshots/mobile-contact.webp) | ![Mobile contact error](./screenshots/mobile-contact-error.webp) | ![Mobile message sent](./screenshots/mobile-contact-sent.webp) | ![Mobile dark home](./screenshots/mobile-dark-home.webp) | ![Mobile dark results](./screenshots/mobile-dark-results.webp) | ![Mobile dark create](./screenshots/mobile-dark-create.webp) |

## 🧭 How to Use

1. 🚀 Press **Boşlaş** (or the **Tadbir yaratiş** tab) and fill in the event form, then press **Tadbir yaratiş**.
2. 🙋 On the join page, each friend types a name and an amount, picks **Click**, **Payme** or **Naqd** and presses **Hissa qöşiş**.
3. 📊 Press **Hisob-kitobni köriş** to open the results. When the last seat is filled, the app offers to open them for you.
4. 🔁 Use **Orqaga** to add more riders, or **Yangi tadbir** to clear the data and start over.
5. 🎬 In a hurry? Press **Demo köriş** on the home page to load a sample trip.
6. 🌓 Switch between light and dark mode with the round button in the header.

## 🧮 How the Split Works

| Value | Formula |
| --- | --- |
| Expected share (join page) | `taxi price ÷ planned seats`, rounded up |
| Rider status | *Tölangan* if the contribution ≥ the expected share, otherwise *Qisman* |
| Fair share (results) | `taxi price ÷ riders who joined`, rounded up |
| Missing money | `taxi price − collected total` (shown while it is above 0) |
| Saving per rider | `taxi price − fair share` (shown once the fare is covered) |
| Header badge | `collected total ÷ taxi price`, capped at 100 % |

## 🚀 Getting Started

```bash
git clone https://github.com/Iqbolshoh/html-event-ride.git
cd html-event-ride
```

Open `index.html` in your browser, or serve the folder:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

An internet connection is needed for the Tailwind CSS, Font Awesome and Google Fonts CDNs.

🌐 **Deploy to GitHub Pages:** push the repo, open *Settings → Pages*, choose the `main` branch and the `/ (root)` folder, then save.

## 🎨 Customizing

- 🚕 **Taxi prices:** edit `taxiPrices` in the `EventRideApp` constructor and the matching `<option>` labels of `#taxiType`.
- 🎬 **Demo trip:** edit the event and riders in `loadDemo()`.
- 🎨 **Theme:** the purple-to-pink gradients live in the `<style>` block (`.btn-gradient`, `.nav-tab.active-tab`, `body` backgrounds) and the Tailwind config at the top.
- 📞 **Contacts:** edit the *Biz bilan boğlaniş* card and the social buttons in the footer.

## 🗂 Structure

```text
html-event-ride/
├── index.html      # the whole app: markup, Tailwind config, styles and the EventRideApp class
├── screenshots/    # README images (WebP)
├── LICENSE
└── README.md
```

## 🛠 Tech Stack

| Technology | Used for |
| --- | --- |
| 🧱 HTML5 | Pages, forms and the results table |
| 🎨 Tailwind CSS (CDN) | Layout, dark mode (`darkMode: 'class'`), custom animations |
| 🪟 Custom CSS | Glassmorphism cards, gradients, scrollbars |
| ⚙️ JavaScript | `EventRideApp` class: tabs, validation, split maths, toasts, theme |
| 💾 localStorage | Saving the event, riders and theme |
| 🔣 Font Awesome 6 | Icons |
| 🔤 Google Fonts | Inter typeface |

## 🤝 Contributing

Contributions are welcome! 🎯

1. 🍴 Fork the repository.
2. 🌿 Create a branch: `git checkout -b feature/my-idea`.
3. 💾 Commit your changes: `git commit -m "feat: add my idea"`.
4. 🚀 Push the branch and open a pull request.

💡 Ideas: removing a rider, editing a contribution, several saved events, a map for the pickup point, a shareable join link.

## 📄 License

This project is licensed under the [MIT License](./LICENSE).

## 📬 Connect with Me

💬 I love meeting new people and discussing tech, business, and creative ideas. Let's connect! You can reach me on these platforms:

<div align="center">

[![Website](https://img.shields.io/badge/Website-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)](https://iqbolshoh.uz)
[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:iilhomjonov777@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/iqbolshoh)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/iqbolshoh)
[![Telegram](https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/+998997799333)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/998997799333)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/iqbolshoh.dev)
[![X](https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/iqbolshoh_dev)
[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@iqbolshoh_dev)

</div>
