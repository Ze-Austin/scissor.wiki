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
      <a href="#authorization">Authorization</a>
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

# Authorization

By including ```user_id=current_user.id``` as a parameter in the ```Link.query.filter_by()``` function, Scissor ensures that users can only interact with the links they created by themselves when visiting the dashboard, history, analytics, update, delete and QR code generation routes.

<p align="right"><a href="#wiki-top">back to top</a></p>

---

# Link Shortening

This is the main purpose of the Scissor web app, so a URL-shortening form is displayed on the [homepage](https://sciz.site/) if the user is logged in. On this form, the original URL field is required to be filled in, while the custom back half field is optional.

If a custom back-half is provided by the user, the site saves this in the database as both the short link and custom path, then maps the custom path to the original URL. If no custom path is given, an algorithm creates a five-character 'short link' string that will be globally unique and then permanently linked to the original URL in the database.

<p align="right"><a href="#wiki-top">back to top</a></p>

---

# QR Code Generation

Scissor generates QR codes via the ```https://sciz.site/<short_link>/qr_code``` route. A new QR code image is generated every time this route is called (with a limit of 10 calls per minute), and stored as in-memory bytes data using ```io.BytesIO()```. 

**Note:** Changing the color of the QR code image to match the site's theme via the [QRCode class](https://pypi.org/project/qrcode) stopped the link from being loaded properly, so that feature was depreciated.

<p align="right"><a href="#wiki-top">back to top</a></p>

---

# Link Display

Upon QR code and short/custom link generation on the homepage, the user is redirected to their [dashboard](https://sciz.site/dashboard).

## Dashboard

The dashboard uses cards to display each generated link's QR code, original link, shortened/custom link, clicks, and creation date. Users will also be able to edit or delete their links and download their QR code images.

## Analytics

This page - accessed via ```https://sciz.site/<short_link>/analytics``` - shows the details of a specified shortened link and its QR code in the same format as the dashboard but optimized for a single card.

If the link passed into the route does not exist, the 404 template is rendered instead.

## History

The user's [link history](https://sciz.site/history) is displayed in a responsive table.

<p align="right"><a href="#wiki-top">back to top</a></p>

---

# Link Management

Link management is carried out via the ```https://sciz.site/<short_link>/edit``` and ```https://sciz.site/<short_link>/delete``` routes. The edit route allows a user to pass a new custom path into their generated link, then it replaces the existing custom path and short link in the database with the updated path.

<p align="right"><a href="#wiki-top">back to top</a></p>

---

# Link Redirection

When a short/custom URL is visited on any web client, Scissor confirms this link's existence in the database and then redirects the client to the original URL. In the database, the number of clicks for that route is then incremented by one.

If the short URL does not exist, the 404 template is rendered instead.

<p align="right"><a href="#wiki-top">back to top</a></p>

---

# Extra Features

## Caching

[Flask-Caching](https://flask-caching.readthedocs.io/en/latest) is used to speed up some routes by storing results in a cache layer.

The global default timeout for the cache is set at 5 minutes, while most routes using caching have their cache timeout set at 30 seconds.

## Rate Limiting

Rate limiting is achieved via [Flask-Limiter](https://flask-limiter.readthedocs.io/en/stable) on the link generation (homepage), QR code generation, and link update routes.

Users are limited to 10 visits to these routes per minute.

<p align="right"><a href="#wiki-top">back to top</a></p>

---

[python]: https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54
[flask]: https://img.shields.io/badge/flask-%23000.svg?style=for-the-badge&logo=flask&logoColor=white
[jinja]: https://img.shields.io/badge/jinja-white.svg?style=for-the-badge&logo=jinja&logoColor=black
[html5]: https://img.shields.io/badge/html5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white
[css3]: https://img.shields.io/badge/css3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white
[sqlite]: https://img.shields.io/badge/sqlite-%2307405e.svg?style=for-the-badge&logo=sqlite&logoColor=white
