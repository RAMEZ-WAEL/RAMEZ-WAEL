# Hi, I'm Ramez

Junior Odoo and Python backend developer in Ankara, finishing a B.Sc. in Software Engineering in January 2027.
I build the internal systems that organisations run on: purchasing, inventory, supplier claims, web shop orders, progress billing, production planning, and the integrations between them.

**Looking for a junior Odoo or Python backend role** in the UAE, Germany or remote. Ready to relocate.

[LinkedIn](https://www.linkedin.com/in/ramezwael) · [ramezwael30@gmail.com](mailto:ramezwael30@gmail.com)

**Short on time?** For Odoo, open [DockClaim](https://github.com/RAMEZ-WAEL/dockclaim). For Django, open [Campus Asset Hub](https://github.com/RAMEZ-WAEL/campus-asset-hub). To click something, open the [ShiftRescue demo](https://ramez-wael.github.io/shiftrescue/examples/ShiftRescue.html).

## Selected work

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/RAMEZ-WAEL/odoo-procurement-portal"><img src="https://raw.githubusercontent.com/RAMEZ-WAEL/odoo-procurement-portal/main/docs/media/05-dashboard.png" alt="Odoo Procurement Portal"></a>
<h3><a href="https://github.com/RAMEZ-WAEL/odoo-procurement-portal">Odoo Procurement Portal</a></h3>
<p>Purchase requests, approvals and tenders inside Odoo. Sealed bids open only when every committee member enters a passphrase. 54 tests. Case study with video, the code is private.</p>
<p><sub>Odoo 18 · Python · PostgreSQL · QWeb</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/RAMEZ-WAEL/dockclaim"><img src="https://raw.githubusercontent.com/RAMEZ-WAEL/dockclaim/main/docs/img/overview.png" alt="DockClaim"></a>
<h3><a href="https://github.com/RAMEZ-WAEL/dockclaim">DockClaim</a></h3>
<p>Gets money back for goods a supplier billed but delivered short or broken. One approval creates the return and the credit note, and the disputed part of the bill cannot be paid. 196 tests.</p>
<p><sub>Odoo 19 · Python · PostgreSQL · Owl</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/RAMEZ-WAEL/orderrelay"><img src="https://raw.githubusercontent.com/RAMEZ-WAEL/orderrelay/main/docs/images/recovery-preview.png" alt="OrderRelay"></a>
<h3><a href="https://github.com/RAMEZ-WAEL/orderrelay">OrderRelay</a></h3>
<p>Every paid WooCommerce order becomes one Odoo sale, even when messages repeat, come late or get lost. Tested against a real store with killed workers and lost answers. 137 tests.</p>
<p><sub>Odoo 19 · Python · PostgreSQL · Owl</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/RAMEZ-WAEL/shiftrescue"><img src="https://raw.githubusercontent.com/RAMEZ-WAEL/shiftrescue/main/docs/images/cover.png" alt="ShiftRescue"></a>
<h3><a href="https://github.com/RAMEZ-WAEL/shiftrescue">ShiftRescue</a></h3>
<p>A machine stops: how many jobs have to move to keep every order on time? Compares recovery plans, and says which one is proven best. <a href="https://ramez-wael.github.io/shiftrescue/examples/ShiftRescue.html">Try it in the browser</a>. 214 tests.</p>
<p><sub>Odoo 19 · Python · OR-Tools · Owl</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/RAMEZ-WAEL/miqdar"><img src="https://raw.githubusercontent.com/RAMEZ-WAEL/miqdar/main/docs/images/trace-en-desktop.png" alt="Miqdar"></a>
<h3><a href="https://github.com/RAMEZ-WAEL/miqdar">Miqdar</a></h3>
<p>A contractor asks for 220,000 and gets 130,000 this month. Explains every step from the site measurement to the native invoice, with the client's review on a phone, in English and Arabic. 145 tests.</p>
<p><sub>Odoo 20 · Python · PostgreSQL · Owl</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/RAMEZ-WAEL/campus-asset-hub"><img src="https://raw.githubusercontent.com/RAMEZ-WAEL/campus-asset-hub/main/docs/screenshots/dashboard.png" alt="Campus Asset Hub"></a>
<h3><a href="https://github.com/RAMEZ-WAEL/campus-asset-hub">Campus Asset Hub</a></h3>
<p>Equipment inventory, reservations and loans. The database itself refuses double bookings: of eight parallel requests, one wins. 250 tests.</p>
<p><sub>Django REST · PostgreSQL · Celery · React</sub></p>
</td>
</tr>
</table>

**Also**

- [Project Management System](https://github.com/RAMEZ-WAEL/project-management-system): Kanban boards for several organisations that never see each other. Indexes cut search from 258 ms to 18 ms on 100,600 tasks. Django REST, PostgreSQL, React. 201 tests.
- [UniConnect](https://github.com/RAMEZ-WAEL/uniconnect) syncs records from two simulated systems that fail on purpose. Safe to run again, and every bad record can be inspected and retried. TypeScript, Fastify, PostgreSQL, React. 143 tests.

## Open source

Submitted a fix to the Odoo Community Association: [OCA/purchase-workflow #3367](https://github.com/OCA/purchase-workflow/pull/3367), under review. The order confirmation message on a purchase request showed the planned date in UTC, one day early for users in Türkiye. The fix comes with a test that reproduces the error.

## How I work

I start from what can go wrong: two people pressing the same button, a step that fails halfway, somebody opening a page that is not theirs. Then I check it with automated tests, CI and written decision records. Every project page lists the bugs that were found, the trade-offs and what is still missing.
