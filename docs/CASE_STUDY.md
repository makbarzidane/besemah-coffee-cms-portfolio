# Case Study - Besemah Coffee CMS

## Background

Many local coffee SMEs need a professional-looking website that can be updated without editing source code. Besemah Coffee CMS was created to address that need by combining a public-facing website with a simple admin panel.

The website highlights coffee products, brand storytelling, testimonials, gallery content, and a direct ordering flow through WhatsApp.

## Project Goals

- Build an online-ready website for a local coffee business.
- Provide an admin CMS so business owners can manage content.
- Create a clean product catalog that works well on desktop and mobile.
- Add basic SEO foundations for search engine indexing.
- Keep the business flow simple by directing orders to WhatsApp.

## Solution

The project was built with CodeIgniter 4 using an MVC structure. Main website content is stored in a database and can be managed from the admin panel.

Visitors can browse products, read brand information, view galleries and testimonials, then contact the business through WhatsApp or the contact form.

## Built Features

- Responsive public website
- Admin CMS
- Product and category management
- Gallery and testimonial management
- Information page management
- Contact form
- Basic SEO
- Dynamic sitemap
- Admin audit log
- Database backup
- Health check endpoint

## Technical Challenges

### PHP Deployment on Vercel

CodeIgniter 4 is a PHP application that is typically deployed on PHP/MySQL hosting. For demo purposes, the project was adapted to run on Vercel using a PHP runtime.

Because Vercel is serverless and does not provide permanent local filesystem storage, the project includes a temporary SQLite fallback so the demo can run without an external database.

### Production Database

A permanent production database should use MySQL/MariaDB on a hosting provider that can be reached by the application. For the current demo, the cPanel MySQL database is not connected to Vercel because remote MySQL access from Vercel timed out.

Recommended production approaches:

- deploy directly to PHP/MySQL hosting such as cPanel, or
- use an external database provider that supports connections from Vercel.

## Result

The website is live on Vercel:

```text
https://besemah-coffee-ci4.vercel.app
```

The homepage, product catalog, contact page, admin login, and sitemap are accessible.

## Portfolio Value

This project demonstrates the ability to build:

- small-business websites
- custom CMS systems
- PHP MVC backends
- database-driven content
- basic SEO implementation
- demo deployment workflows
- project documentation

It is suitable as a web developer portfolio project for small-business websites, custom CMS development, and product catalog systems.
