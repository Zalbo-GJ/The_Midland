<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/hero-dark.svg">
  <img src="docs/hero-light.svg" alt="The Midland: Website for a beach resort hotel, with a room booking form backed by MySQL." width="100%">
</picture>

<p align="center">
  <a href="#-quick-start"><img src="https://img.shields.io/badge/Quick_start-30363d?style=for-the-badge" alt="Quick start"></a>
  <br>
  <img src="https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white" alt="PHP"> <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL"> <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5"> <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css&logoColor=white" alt="CSS3"> <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript">
</p>

<table>
  <tr>
    <td width="50%" valign="top">📄&nbsp; Home page with a full-screen hero and a mobile hamburger menu</td>
    <td width="50%" valign="top">🌗&nbsp; Themed rooms page and a contact page</td>
  </tr>
  <tr>
    <td width="50%" valign="top">🛎️&nbsp; Booking form for guests, dates and room preference (connecting, adjoining or adjacent)</td>
    <td width="50%" valign="top">🛎️&nbsp; Bookings stored in MySQL with PHP (mysqli)</td>
  </tr>
</table>

<h3 align="center">📸 Screens</h3>

<table>
  <tr>
    <td width="50%" align="center" valign="top"><a href="docs/screens/01-welcome.jpg"><img src="docs/screens/01-welcome.jpg" alt="Welcome: Full-screen hero"></a><br><b>Welcome</b><br><sub>Full-screen hero</sub></td>
    <td width="50%" align="center" valign="top"><a href="docs/screens/02-find-a-stay.jpg"><img src="docs/screens/02-find-a-stay.jpg" alt="Find a stay: Search bar and featured resorts"></a><br><b>Find a stay</b><br><sub>Search bar and featured resorts</sub></td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top"><a href="docs/screens/03-gallery.jpg"><img src="docs/screens/03-gallery.jpg" alt="Gallery: Photo grid of the hotels"></a><br><b>Gallery</b><br><sub>Photo grid of the hotels</sub></td>
    <td width="50%" align="center" valign="top"><a href="docs/screens/04-booking.jpg"><img src="docs/screens/04-booking.jpg" alt="Booking: Room booking form saved to MySQL"></a><br><b>Booking</b><br><sub>Room booking form saved to MySQL</sub></td>
  </tr>
</table>

<details>
<summary><b>🧭 How it works</b></summary>

```mermaid
flowchart LR
  G([Guest]) --> P[PHP pages]
  P -->|booking form| B[PHP handler]
  B --> D[(MySQL)]
```

</details>

<a id="-quick-start"></a>

<details>
<summary><b>🚀 Quick start</b></summary>

You need PHP and MySQL, for example with XAMPP or MAMP.

```bash
git clone https://github.com/Zalbo-GJ/The_Midland.git
```

Put the folder in your server's web root, set your database details in `connect.php`, then open `index.php` in the browser.

</details>

<details>
<summary><b>🧰 Tech stack</b></summary>

| Layer | Tools |
| --- | --- |
| Frontend | HTML, CSS, JavaScript, Font Awesome |
| Backend | PHP |
| Database | MySQL |

</details>

<p align="right"><sub>Made by <a href="https://github.com/Zalbo-GJ">Zalbo</a> · more projects on my profile</sub></p>
