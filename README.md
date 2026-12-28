# Q3 2026-27 User Access Review

**Review date:** 30 November 2026 (exports taken at 09:00 IST)

## Files in this repository
- `findings.csv` — Complete list of access review findings (50 findings)

---

## Message to the IT Team

Hi IT team,

I have completed the Q3 2026-27 access review for Ghatpath Coach Lines. The full list of findings is in `findings.csv`. Most items are routine: disable leaver and expired-contractor accounts within 1 working day, and tidy extra roles and service-account owners within 5 working days.

**Most urgent — possible security incident (Critical):**
**Aarti Deshpande (GCL-0181)** left the company on **14 November 2026**, but her accounts remained enabled and show activity after her exit date:
- **Directory:** last logon on **22 Nov 2026 at 22:11 IST**
- **VPN:** sessions started on **15 Nov 2026 at 00:35 IST** and **21 Nov 2026 at 22:10 IST**

Because this violates the access policy after her exit and could indicate unauthorized access, please **escalate to the security lead today as a possible incident, disable all of her accounts, and keep all logs. Do not contact the former employee.**

**Other High-priority items (disable within 1 working day):**
- **Harshad Shaikh (GCL-0182)** — leaver (exit 16-10-2026); still enabled in directory, VPN, and finance.
- **Madhuri Gavade (GCL-0037)** — leaver (exit 30-09-2026); VPN still enabled.
- **Pallavi Hiremath (GCL-0049)** — leaver (exit 30-10-2026); Booking Console account still enabled (Locked).
- **Ashwini Ghorpade (GCL-0138)** — leaver (exit 31-10-2026); Booking Console still enabled with a **post-exit login on 02 Nov 2026 10:12 IST (Critical)**.
- **Nikhil Ghorpade (GCL-0028)** — leaver (exit 14-08-2026); Booking Console still enabled.
- **Seema Pujari (CTR-04)** — expired contractor (access ended 31-10-2026); still enabled in directory and Booking Console.
- **Kailas Sawant (CTR-12)** — expired contractor (access ended 15-11-2026); VPN still enabled.

Please confirm once the Critical and High-priority items have been actioned.

Thanks,
Srinjoy Sahu
