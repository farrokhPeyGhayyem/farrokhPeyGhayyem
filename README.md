<p align="center">
  <img src="./assets/hero.svg" width="100%" alt="Farrokh PeyGhayyem, full-stack developer: design, front end and back end">
</p>

> [!NOTE]
> **Not seeing much activity here? I'm busy on my company's GitLab.** Most of my work happens there, in private repositories, so GitHub shows almost none of it. [See my real activity](#where-my-work-lives).

I design and build online businesses from the first screen to the database: shops, multi-vendor marketplaces, booking systems and company sites. I do the design, the front end and the back end myself, so you deal with one person for the whole product. Most of my time goes into one modular Laravel platform that runs all of them from a single codebase, where each site switches on only the modules it needs.

<p align="center">
  <img src="./assets/launch.svg" width="100%" alt="From sketch to launch: I do the design, the front end in Blade or React, and the back end with Laravel">
</p>

<p align="center">
  <a href="https://www.instagram.com/farrokhghayyem/"><img src="./assets/contact.svg" width="290" alt="Tell me about your project"></a>
</p>

## Live projects

Samples from the last three years at Shazin, where I developed the back end. The code is private, but the sites are online:

<table>
  <tr>
    <td width="33%"><a href="https://3mbricks.com"><b>3mbricks</b></a><br>LEGO shop</td>
    <td width="33%"><a href="https://machy.club"><b>Machy</b></a><br>Online sports court booking</td>
    <td width="33%"><a href="https://golnarnikandandan.com"><b>Golnar Nikan Dandan</b></a><br>Dental products supplier</td>
  </tr>
  <tr>
    <td width="33%"><a href="https://techniquecrusher.com"><b>Technique Crusher</b></a><br>Stone-crushing machinery</td>
    <td width="33%"><a href="https://cibonsazeh.com"><b>Cibon Sazeh Mehr</b></a><br>Structural engineering and EPC</td>
    <td width="33%"><a href="https://pavanco.ir"><b>Pavan</b></a><br>Filing and archive equipment</td>
  </tr>
  <tr>
    <td width="33%"><a href="https://seenakhl.com"><b>Seenakhl</b></a><br>Wholesale and retail menswear</td>
    <td width="33%"><a href="https://new.novateb.com/en"><b>NovaTeb Pars</b></a><br>Medical and dental biomaterials</td>
    <td width="33%"><a href="https://bricklink.ir"><b>BrickLink Iran</b></a><br>Multi-vendor LEGO marketplace</td>
  </tr>
  <tr>
    <td width="33%"><a href="https://academy.arpamed.ir"><b>Arpamed Academy</b></a><br>Dental training platform</td>
    <td width="33%"><a href="https://monhanistore.com"><b>Monhani</b></a><br>Sewing ruler shop</td>
    <td width="33%"><a href="https://mina-haghi.com"><b>Mina Haghi</b></a><br>Fashion designer and teacher</td>
  </tr>
  <tr>
    <td width="33%"><a href="https://sevimmah.com"><b>Sevimmah</b></a><br>Fancy goods shop</td>
    <td colspan="2"><b>Want to see my newest work?</b><br><a href="https://t.me/farrokhghayyem">Message me on Telegram</a> and I'll show you.</td>
  </tr>
</table>

## Where my work lives

If I look inactive on GitHub, it's because I'm coding on my company's private GitLab instead. This is what the last year there looked like:

<p align="center">
  <img src="./assets/activity.svg" width="100%" alt="Over 4,300 commits, 67 modules, over 5,800 automated tests and over 100 AI agent tools, with a calendar of daily commits over the last year">
</p>

<sub>Totals since July 2024, counted from the private repositories in December 2026.</sub>

## What I've built

- **Multi-vendor marketplace:** seller accounts, offers and their review, commissions, settlements, and order returns with refunds.
- **Checkout and payments:** several payment gateways, wallet, discounts, shipping zones and invoices, with row locking so that stock and balances stay correct when orders arrive together.
- **Shop management for AI assistants:** an MCP server that lets an assistant manage products, content and sales reports, limited to the permissions the site admin grants.
- **Live sync between two stores:** stock and prices update in both directions over HMAC-signed requests.
- **Interfaces and admin panels:** I design the screens and build them, in light and dark mode, including a page builder where site owners edit pages, menus, forms and SEO themselves.
- **Release pipeline:** one command versions the platform and ships it to the chosen sites through GitLab CI, with rollback.

## How I structure code

<p align="center">
  <img src="./assets/flow.svg" width="100%" alt="A request goes through a single-action controller, the logic layer and a repository to the database, while events and queues handle side work">
</p>

Every feature is its own module with its own repository, and every request takes the same path through it. That keeps a large codebase predictable: you know where a rule lives before you open the file.

## Tools I use

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/tools-dark.svg">
    <img src="./assets/tools-light.svg" alt="PHP, Laravel, MySQL, Redis, GraphQL, JavaScript, React, Tailwind CSS, Bootstrap, GitLab, Git">
  </picture>
</p>

Also Blade, Livewire, Laravel Octane, Sanctum, Pest, REST APIs and MCP.

## Work with me

Alongside my company work, I take on my own projects. If you want a custom Laravel website, I design it, build it and launch it, with the front end that suits you:

- **Laravel MVC with Blade:** one simple codebase, a good fit for company sites, shops and admin panels.
- **React with a Laravel API:** a good fit for app-like interfaces, or when a mobile app will use the same back end.

I can also add payments to your site, build an API for your app, or put an existing Laravel project in order. Send me a few lines about what you need on [Telegram](https://t.me/farrokhghayyem) or [Instagram](https://www.instagram.com/farrokhghayyem/).
