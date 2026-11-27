# ArtGallery

An online fine art marketplace and auction platform built with Django, enabling artists to showcase, sell, and auction artworks while allowing buyers and collectors to browse, bid using Bidcoins, and purchase art online[cite: 4, 10, 14, 15, 28, 52].

## Overview

**ArtGallery** connects artists, collectors, and art enthusiasts on a single web platform, combining fixed-price artwork sales with auction listings[cite: 4, 10, 11]. Developed by **Prathamesh Anil Patkar** under the guidance of **Asst. Prof. S. B. Tambe** (Department of Information Technology, Sant Rawool Maharaj Mahavidyalaya, Kudal — affiliated with the University of Mumbai)[cite: 1, 2].

## Key Features

- **Role-Based Access & Dashboards:** Separate workflows and views for Artists, Customers/Members, and Admins, including registration, login, logout, and profile management[cite: 20, 28, 32, 37].
- **Artwork Sales & Auctions:** Artists can upload artworks for sale or create auction listings with starting bids and descriptions; buyers can view active auctions, closed auctions, and artworks for sale[cite: 20, 28, 34, 38, 41].
- **Bidding & Bidcoins:** Buyers can purchase Bidcoins and place bids on active auctions, with bid balance tracking and auction settlement upon closing[cite: 24, 42, 44, 53].
- **Watchlist, Cart & Checkout:** Users can add artworks or auctions to a watchlist, manage items in a shopping cart, buy directly, and submit shipping/billing details and payment methods at checkout[cite: 28, 38, 43, 50, 51].
- **Search & Comments:** Keyword search across products/artworks and commenting on auction items[cite: 38, 44, 47].

## Tech Stack

- **Backend:** Django (Python)[cite: 15, 20, 39]
- **Frontend:** HTML5, CSS, Tailwind CSS (v2.2.19 via CDN), and `django-widget-tweaks`[cite: 14, 36, 37]
- **Database:** Relational schema designed with tables such as `User`, `Artwork`, `Auction`, `Bid`, `Cart`, and `Payment` (Oracle noted in the technology survey; standard Django ORM/database configuration in views)[cite: 15, 29, 30, 41]
- **Development Tools:** Visual Studio Code, Draw.io, StarUML, Canva, and Bootstrap[cite: 71]

## System Requirements

- **Developer Side:**
  - **Software:** HTML, CSS, Django; Windows 10 or later[cite: 20]
  - **Hardware:** Ryzen 3 processor (or equivalent), minimum 4 GB RAM, 1 TB hard disk space[cite: 20]
- **Client Side:**
  - **Browser:** Google Chrome, Mozilla Firefox, or Internet Explorer[cite: 21]
  - **OS:** Windows 7 and above[cite: 21]

## Getting Started

1. **Set up Python & Django:** Ensure Python and Django (along with `django-widget-tweaks`) are installed in your environment[cite: 15, 20, 36].
2. **Configure Database & Settings:** Configure your database connection and URL routes in your Django project settings (`settings.py` and `urls.py`)[cite: 15, 29, 41].
3. **Run Migrations & Start Server:**
   ```bash
   python manage.py makemigrations
   python manage.py migrate
   python manage.py runserver
