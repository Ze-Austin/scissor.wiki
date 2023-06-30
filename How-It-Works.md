<a name="wiki-top"></a>

---

<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#setup">Setup</a>
      <ul>
        <li><a href="#built-with">Built With</a></li>
        <li><a href="#codebase-structure">Codebase Structure</a></li>
        <li><a href="#database">Database</a></li>
        <li><a href="#domain">Domain</a></li>
        <li><a href="#deployment">Deployment</a></li>
      </ul>
    </li>
    <li>
      <a href="#authentication">Authentication</a>
    </li>
    <li>
      <a href="#link-shortening">Link Shortening</a>
    </li>
    <li>
      <a href="#qr-code-generation">QR Code Generation</a>
    </li>
    <li>
      <a href="#link-display">Link Display</a>
      <ul>
        <li><a href="#dashboard">Dashboard</a></li>
        <li><a href="#analytics">Analytics</a></li>
        <li><a href="#history">History</a></li>
      </ul>
    </li>
    <li>
      <a href="#link-management">Link Management</a>
    </li>
    <li>
      <a href="#link-redirection">Link Redirection</a>
    </li>
    <li>
      <a href="#extra-features">Extra Features</a>
      <ul>
        <li><a href="#caching">Caching</a></li>
        <li><a href="#rate-limiting">Rate Limiting</a></li>
      </ul>
    </li>
  </ol>
  <p align="right"><a href="#wiki-top">back to top</a></p>
</details>

---

# Setup

## Built With:

![Python][python]
![Flask][flask]
![Jinja][jinja]
![HTML5][html5]
![CSS3][css3]
![SQLite][sqlite]

## Codebase Structure

The Scissor project follows a common codebase structure for web apps built with Python. The main components and directories include:

* ```website```: Contains the site's logic and routes.
  * ```__init__.py```:  Configuration file for the application.
* ```static ```: Contains static files such as CSS, logos, and screenshots.
* ```templates```: Contains HTML templates for rendering web pages.
* ```scissor```: Contains the virtual environment's files.
* ```migrations```: Manages database migrations using Flask-Migrate.
* ```requirements.txt```: Lists the required Python dependencies.


## Database

Scissor uses an online PostgreSQL database, a free service from [Render](https://render.com/docs/databases). The two tables/models in the database are User and Link, which respectively store user details and URL-related data.

## Domain

The [sciz.site](https://sciz.site/) domain was purchased from [namecheap](https://www.namecheap.com/domains/).

## Deployment

The Scissor web service is deployed automatically on [Render](https://render.com/docs/web-services) from [the GitHub repository](https://github.com/Ze-Austin/scissor).

<p align="right"><a href="#wiki-top">back to top</a></p>

---

# Authentication

Users are required to be logged in to use the website. This is to enable the database to map generated links and QR codes to the specific users who created them; thus making sure that each user can only view, edit or delete the links they created.

* Routes: [sign up](https://sciz.site/signup) . [log in](https://sciz.site/login) . [log out](https://sciz.site/logout)

If an unauthenticated user tries to access a protected route, they get redirected to the [login](https://sciz.site/login) page with an error message.

<p align="right"><a href="#wiki-top">back to top</a></p>

---

# Link Shortening

This is the main purpose of the Scissor web app, so a URL-shortening form is displayed on the [homepage](https://sciz.site/) if the user is logged in. 

<p align="right"><a href="#wiki-top">back to top</a></p>

---

# QR Code Generation

<p align="right"><a href="#wiki-top">back to top</a></p>

---

# Link Display

## Dashboard

## Analytics

## History

<p align="right"><a href="#wiki-top">back to top</a></p>

---

# Link Management

<p align="right"><a href="#wiki-top">back to top</a></p>

---

# Link Redirection

<p align="right"><a href="#wiki-top">back to top</a></p>

---

# Extra Features

## Caching

## Rate Limiting

<p align="right"><a href="#wiki-top">back to top</a></p>

---

[python]: https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54
[flask]: https://img.shields.io/badge/flask-%23000.svg?style=for-the-badge&logo=flask&logoColor=white
[jinja]: https://img.shields.io/badge/jinja-white.svg?style=for-the-badge&logo=jinja&logoColor=black
[html5]: https://img.shields.io/badge/html5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white
[css3]: https://img.shields.io/badge/css3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white
[sqlite]: https://img.shields.io/badge/sqlite-%2307405e.svg?style=for-the-badge&logo=sqlite&logoColor=white
