# Osator

**Furniture production and inventory** · [Bartłomiej Klein](https://github.com/chatdomglamour-beep)

## When is a set ready for upholstery?

A single item may be in stock while the rest of a set still needs sewing. I built the production and warehouse part of an ERP so a supervisor can assign work against stock levels and order deadlines.

![Supervisor dashboard, work allocation and stock of finished furniture](demo-osator.gif)

## How it works

- Use the production board to allocate work and spot missing materials.
- Scan a QR code to open a job card on a phone. Completing the job updates stock and calculates piecework pay.
- Reverse an incorrect inventory operation from the supervisor’s view.

**The matching set rule** keeps pieces together. When the last cover is sewn, the system assigns the whole set to one upholsterer.

## Stack

Node.js · SQLite · Progressive Web App · BaseLinker

---

[Portfolio](https://claude.ai/artifact/Sfk8EFDCGEccWpc5dfjGQ4) · [LinkedIn](https://www.linkedin.com/in/bart%C5%82omiej-klein-08495b454/)
