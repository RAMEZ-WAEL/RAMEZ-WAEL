# Hi, I'm Ramez

Junior Odoo and Python backend developer in Ankara, finishing a B.Sc. in Software Engineering in January 2027.
Most of my work is Odoo modules and Django backends for things companies do every day, like purchasing, stock, supplier claims, web shop orders and production planning.

**Looking for a junior Odoo or Python backend role** in the UAE, Germany or remote. Ready to relocate.

[LinkedIn](https://www.linkedin.com/in/ramezwael) · [ramezwael30@gmail.com](mailto:ramezwael30@gmail.com)

If you only open one project, take [DockClaim](https://github.com/RAMEZ-WAEL/dockclaim) for Odoo or [Campus Asset Hub](https://github.com/RAMEZ-WAEL/campus-asset-hub) for Django. [ShiftRescue](https://ramez-wael.github.io/shiftrescue/examples/ShiftRescue.html) has a demo that runs in the browser.

## Projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/RAMEZ-WAEL/odoo-procurement-portal"><img src="https://raw.githubusercontent.com/RAMEZ-WAEL/odoo-procurement-portal/main/docs/media/05-dashboard.png" alt="Odoo Procurement Portal"></a>
<h3><a href="https://github.com/RAMEZ-WAEL/odoo-procurement-portal">Odoo Procurement Portal</a></h3>
<p>Purchase requests, approvals and tenders inside Odoo. A sealed bid opens only after every committee member has entered a passphrase. The code is private, so this one is a case study with a video. 54 tests.</p>
<p><sub>Odoo 18 · Python · PostgreSQL · QWeb</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/RAMEZ-WAEL/dockclaim"><img src="https://raw.githubusercontent.com/RAMEZ-WAEL/dockclaim/main/docs/img/overview.png" alt="DockClaim"></a>
<h3><a href="https://github.com/RAMEZ-WAEL/dockclaim">DockClaim</a></h3>
<p>For when a supplier bills 100 units and only 85 good ones arrive. The buyer approves a claim, Odoo creates the return and the credit note, and the disputed part of the bill is blocked from payment. 196 tests.</p>
<p><sub>Odoo 19 · Python · PostgreSQL · Owl</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/RAMEZ-WAEL/orderrelay"><img src="https://raw.githubusercontent.com/RAMEZ-WAEL/orderrelay/main/docs/images/recovery-preview.png" alt="OrderRelay"></a>
<h3><a href="https://github.com/RAMEZ-WAEL/orderrelay">OrderRelay</a></h3>
<p>Brings paid WooCommerce orders into Odoo without duplicates, and finds the ones whose webhook never arrived. I tested it against a real store while killing workers and dropping answers. 137 tests.</p>
<p><sub>Odoo 19 · Python · PostgreSQL · Owl</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/RAMEZ-WAEL/shiftrescue"><img src="https://raw.githubusercontent.com/RAMEZ-WAEL/shiftrescue/main/docs/images/cover.png" alt="ShiftRescue"></a>
<h3><a href="https://github.com/RAMEZ-WAEL/shiftrescue">ShiftRescue</a></h3>
<p>When a machine breaks down, it compares ways to reschedule the work orders with as few changes as possible. Uses Google OR-Tools. <a href="https://ramez-wael.github.io/shiftrescue/examples/ShiftRescue.html">Browser demo</a>. 214 tests.</p>
<p><sub>Odoo 19 · Python · OR-Tools · Owl</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/RAMEZ-WAEL/miqdar"><img src="https://raw.githubusercontent.com/RAMEZ-WAEL/miqdar/main/docs/images/trace-en-desktop.png" alt="Miqdar"></a>
<h3><a href="https://github.com/RAMEZ-WAEL/miqdar">Miqdar</a></h3>
<p>Progress billing for construction. If the site asks for 220,000 and the invoice says 130,000 is due, you can click through every deduction down to the record behind it. In English and Arabic. 145 tests.</p>
<p><sub>Odoo 20 · Python · PostgreSQL · Owl</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/RAMEZ-WAEL/campus-asset-hub"><img src="https://raw.githubusercontent.com/RAMEZ-WAEL/campus-asset-hub/main/docs/screenshots/dashboard.png" alt="Campus Asset Hub"></a>
<h3><a href="https://github.com/RAMEZ-WAEL/campus-asset-hub">Campus Asset Hub</a></h3>
<p>Equipment inventory, reservations and loans for university departments. Double bookings are blocked by a PostgreSQL constraint, which I tested with eight requests at once. 250 tests.</p>
<p><sub>Django REST · PostgreSQL · Celery · React</sub></p>
</td>
</tr>
</table>

Two older ones:

- [Project Management System](https://github.com/RAMEZ-WAEL/project-management-system): a Kanban board and task tracker for several organisations in one system. Search went from 258 ms to 18 ms on 100,600 tasks after I added the right indexes. Django REST, PostgreSQL, React. 201 tests.
- [UniConnect](https://github.com/RAMEZ-WAEL/uniconnect): syncs student and staff records from two simulated systems into PostgreSQL. Bad records are kept with the error so they can be fixed and retried. TypeScript, Fastify, PostgreSQL, React. 143 tests.

## Open source

I have a pull request under review at the Odoo Community Association: [OCA/purchase-workflow #3367](https://github.com/OCA/purchase-workflow/pull/3367). When an order was confirmed, the message on the purchase request showed the planned date in UTC, so users in Türkiye saw the day before.

## How I work

I spend a lot of time trying to break my own projects. Two people press the same button at once, a step fails halfway, somebody opens a page that isn't theirs. When something breaks, I write a test that fails first and then fix it. The README of each project lists what I found and what is still missing.
