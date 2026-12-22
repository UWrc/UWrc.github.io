---
slug: 2026-december-maintenance
title: December 2026 Maintenance Update and Year in Review
author: Kristen Finch
author_title: Director of Research Computing Solutions
author_url: https://github.com/finchnsnps
author_image_url: https://avatars.githubusercontent.com/u/22206944?v=4
tags: [klone,hyak,hpc,supercomputer,tillicum,kopah,globus,updates,office hours,events]
---

As we approach the end of another year, we want to reflect on the work happening across the UW research community. We are grateful to provide the computing resources and support that help make this work possible. From ongoing research to publications and academic milestones, it is a privilege to support your efforts.

## System Maintenance: December Updates and What's Next

We completed a maintenance window on December 8 across Hyak Klone and Tillicum. During this work, we updated system images, upgraded the kernel across all systems, and upgraded Slurm, Globus, and Open OnDemand (OOD). On Klone, we also replaced a critical NVMe drive in the GPFS storage cluster.

Kopah maintenance was also completed in December, refreshing Kopah security and stability.

### December 29: Additional Maintenance

Rather than waiting for our previously planned January 12 maintenance, we have moved our next maintenance window forward to **Tuesday, December 29, from 9 AM–5 PM**. There will be no scheduled maintenance in January 2027.

This additional maintenance is intended to address login node instability on Klone following the December 8 GPFS upgrade. We want to resolve these intermittent disruptions as soon as possible rather than leave users waiting until January. We will also perform a kernel refresh to apply security updates released since December 8.

The following services will be affected:

- **Hyak Klone:** Computing services and login nodes will be unavailable during maintenance.
- **Tillicum:** Computing services will be unavailable during maintenance.
- **Globus:** Transfers involving affected endpoints will be interrupted.
- **Kopah:** Expected to remain online and fully operational.

Please plan jobs and data transfers accordingly.

### Changes to Globus Gateways

Also effective December 29, we will discontinue support for the standard Globus gateways for Hyak Klone, Tillicum, and the OneDrive connector. Going forward, only the High Assurance gateways will be supported for these endpoints. High Assurance provides stronger security controls and more detailed logging, helping strengthen the security of our shared research computing infrastructure.

**Important:** Any transfers still in progress through the standard gateways when they are removed will be canceled. Users will need to restart those transfers using the corresponding High Assurance gateways.

Kopah will continue to support both standard and High Assurance gateways to facilitate sharing and collaboration.

### Other Service Updates

**Klone STF resource limits**

The Research Computing Club has implemented two changes to STF resources:

- **Job time limit:** Maximum job time is now three days across all STF partitions, effective November 24, 2026.
- **Storage allocation:** Individual storage limits have been reduced from 1,500 GB to 1,000 GB, effective December 8.

Users exceeding the new storage limit must relocate data elsewhere. Writing to `/gscratch/stf` will remain restricted until usage is below 1,000 GB. Questions about these policy changes can be directed to hpcc@uw.edu.

**Tillicum Open OnDemand updates**

With the enablement of CPU-only jobs on Tillicum, we have added RStudio to the available Open OnDemand interactive applications. Users can also check out our [RStudio tutorial](https://github.com/UWrc/r_rstudio_tutorial) for guidance on building custom containers for their workflows.

**Upcoming Tillicum rate changes**

Starting December 26, 2026, with the January 2027 billing cycle, the Tillicum base rate will increase to **$1.23 per billable GPU hour**. CPU-only jobs will be billed at 0.016 times the base rate, or approximately **$0.02 per allocated CPU hour**.

## 2026: The Year in Review

Researchers made substantial use of our on-premises solutions in 2026. Here are some highlights from this year's usage:

**Tillicum**
- 1,145,075 GPU hours
- 8,176,769 CPU hours

This year, we partnered with the [Research Computing Club](https://depts.washington.edu/uwrcc/) to expand student access to Tillicum. Since launching the program in Spring Quarter 2026, we have provided computing credits to **156 students**. We are excited to see students putting these resources to work in their research and coursework.

**Hyak Klone**
- 5,004,837 GPU hours
- 234,880,709 CPU hours

**Kopah**
- 36 new accounts provisioned
- Approximately 1.6 PB of data currently stored

Thank you to everyone who uses our services and contributes to the Hyak community. Your engagement, reports, and feedback help us understand how our systems are performing and identify opportunities to improve.

## Looking Ahead: New Services Coming in 2027

We have two new services planned for 2027 that will expand storage and secure computing options for the UW research community. We look forward to announcing early access opportunities in the coming months.

**Alki: Research Storage**

Alki is a high-capacity network storage solution designed to address a significant gap in our current services by providing reliable, scalable, and cost-effective research data storage. It will be accessible from our high-performance computing clusters, including Klone and Tillicum, as well as from local systems in research labs and individual laptops.

**Lakit: Secure Research Computing**

Lakit will provide a secure computing and storage environment to meet the growing needs of researchers working with restricted and sensitive data. It is designed to support specialized computational workloads, with an initial focus on requirements associated with NIST 800-171 and CMMC Level 2. We are also working toward establishing support for PHI and HIPAA workloads.

Together, Alki and Lakit represent important investments in expanding research computing at UW and advancing our mission to provide accessible, sustainable, and cost-effective solutions.

## The Changing Landscape of Cybersecurity

Cybersecurity threats are becoming more frequent and sophisticated, with malicious actors increasingly using AI to put research data and intellectual property at risk. We are also seeing a growing number of critical security patches that may require prompt deployment outside of scheduled maintenance cycles. Keeping our systems current and protected is more important than ever.

We recognize the impact that frequent maintenance windows have on your research and appreciate your feedback. In 2027, we will work to reduce scheduled maintenance while maintaining our commitment to system security and reliability. However, we must retain the ability to call emergency maintenance when critical vulnerabilities or emerging threats require an immediate response.

We appreciate your understanding and trust as we balance system availability with our responsibility to safeguard the research infrastructure and the work it supports.

## Hyak Team Holiday Break

From December 21 through January 4, the Hyak team will be operating with reduced staffing as we take time to rest and spend the holidays with our families. We will remain on call for critical issues and respond as needed.

Please continue to report issues through [help@uw.edu](mailto:help@uw.edu) or our [Support Request Form](https://uwconnect.uw.edu/it?id=sc_cat_item&sys_id=9e0fe8b58718fa906f1997dd3fbb35f3). Non-urgent requests may take longer than usual to receive a response. We appreciate your patience.

We hope you find time over the holidays to enjoy some well-deserved rest. Happy computing, and Happy New Year!
