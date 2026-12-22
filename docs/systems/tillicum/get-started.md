---
title: Get Started on Tillicum
---

## Prerequisites

Before getting started on Tillicum, make sure you've completed the common onboarding steps:

1. [**Join a Group**](/docs/getting-started/join-group) — Get added to a Hyak group account
2. [**Create Your Account**](/docs/getting-started/account-creation) — Set up your UW research computing account
3. [**Activate Your Account**](/docs/getting-started/account-activation) — Complete account activation
4. [**SSH Login**](/docs/getting-started/ssh-login) — Connect to the cluster via SSH

---

## Tillicum Onboarding Training

***New to Tillicum?*** We have prepared a guided introduction to the Tillicum GPU cluster at the University of Washington.

Check it out here → [**Tillicum Onboarding Training**](https://github.com/UWrc/tillicum-onboarding)

---

## Project Allocations

**Tillicum is available to:**
* UW faculty, academic staff, and research units.
* UW affiliates supported by a sponsoring department.
* A UW worktag is required to enroll in this service.

**Eligible and ready to try it?**
* Sign up for a project allocation to start using Tillicum → [**Tillicum Access Request Form**](https://uwconnect.uw.edu/sp?id=sc_cat_item&sys_id=aabee72f87ae6210e385333e3fbb3581)
* See if Tillicum is right for you → Select the **Demo Account Option** → [**Tillicum Access Request Form**](https://uwconnect.uw.edu/sp?id=sc_cat_item&sys_id=aabee72f87ae6210e385333e3fbb3581)
  * Demo accounts are limited to 100 GPU hours and 100GB of dedicated project storage.

:::tip Tillicum GPU Credits for Students

UW students can now apply for **$250 in Tillicum GPU computing credits** to support research projects, class work, and technical exploration that benefit from high-performance GPUs. Tillicum features NVIDIA H200 GPUs and is designed for workloads that can take advantage of large GPU memory or multi-GPU scaling. 

These credits are provided by the [**Research Computing Club**](https://depts.washington.edu/uwrcc/), with funding from [**Student Technology Fees**](https://techfee.uw.edu/), to help expand student access to advanced research computing resources. 

[**Learn more and apply**](https://depts.washington.edu/uwrcc/tillicum/).
:::
---
## Pay-as-you-go by the GPU Hour

***Your first 100 GPU hours are free!***

On Tillicum, computing units are "GPU Hours" and are applied to all jobs scheduled with [**Slurm**](/docs/systems/tillicum/scheduling-jobs).

:::important Tillicum Usage Rates
***GPU Hour*** = Elapsed Time x ***N*** GPUs

**Usage Rate: $1.23/GPU Hour** - Billing is monthly and handled as a subscription in UWIT's ITBill system.

Every scheduled job on Tillicum is subject to the usage rate. For jobs on the `gpu-h200` partition, 1 GPU unit is 1 full H200 GPU with 141 GB GPU memory.

**CPU-only jobs** are also available on Tillicum for workloads that don't require a GPU. CPU-only jobs use a rate multiplier of **0.016**, which is approximately **$0.02 per CPU hour**. To run a CPU-only job, submit to the `cpu` partition without requesting any GPUs.
:::

Tillicum Processes ***not*** subject to charge: 
* [**storage**](/docs/systems/tillicum/storage)
* data [**import, export**](/docs/guides/data-transfer/globus)
* data parsing, manipulation
* code development on the Login node (any code development via a Slurm Job in subject to charge)

---


## Two Factor Authentication

UW policy is that all services require 2 factor authentication (2FA) by default as a security posture. Please go to [**this 2FA page**](https://identity.uw.edu/2fa/) and ensure you have 2FA enabled and configured before proceeding with this tutorial.

:::important
You need 2FA to log onto any UWIT Research Computing cluster.
:::

## Logging in with SSH

Once you have your account and 2FA set up, you can use `ssh` to log into `tillicum`. `ssh` is the most common method of logging into the cluster using the command-line interface (CLI).

**Mac:**
If you're using any Linux or Linux-like system (e.g., MacOS, BSD) you probably already have a Terminal installed by default. Locate Terminal in your Applications directory on your Mac.

**Windows:**
Newer versions of Windows have a new Linux sub-system so there are native options to bring up a local terminal. Alternatively, you can login to `tillicum` using Command Prompt or Windows Powershell. Other options include [**PuTTY**](https://www.putty.org/) and [**Git Bash - use "The Bash Shell" with Git installed on Windows from this link for a video with install instructions.**](https://carpentries.github.io/workshop-template/install_instructions/#shell).

Once you have a shell open in Terminal or any of the Windows options, you can login with the following command by replacing the word `UWNetID` with your UW Net ID. Then you will be prompted to enter your password for your UW Net ID. You'll know it worked when you see the "Tillicum AI" welcome message printed to your screen.

```js
ssh UWNetID@tillicum.hyak.uw.edu
```
```js
Enter a passcode or select one of the following options:

 1. Duo Push to XXX-XXX-1234
 2. Phone call to XXX-XXX-1234

Passcode or option (1-2): 1
Success. Logging you in...
      _____ _ _ _ _                           _    ___ 
     |_   _(_) | (_) ___ _   _ _ __ ___      / \  |_ _|
       | | | | | | |/ __| | | | '_ ` _ \    / _ \  | | 
       | | | | | | | (__| |_| | | | | | |  / ___ \ | | 
       |_| |_|_|_|_|\___|\__,_|_| |_| |_| /_/   \_\___|

This login node is meant for interacting with the job scheduler and 
transferring data to and from Tillicum. Please work by requesting an 
interactive session on (or submitting batch jobs to) compute nodes.

Visit the HYAK website for more documentation:
https://hyak.uw.edu/docs/

Questions? E-mail help@uw.edu with "hyak" in the subject.

Run "scontrol show res" to see any reservations in place that will 
prevent your jobs from running with the reason "ReqNodeNotAvail".
```

:::warning
Too many incorrect login attempts will result in a IP ban, which could last up to an hour.
:::

When you first ssh into `tillicum` you land on one of the two login nodes (e.g., `tillicum-login01`). Login nodes are shared amongst all users to **transfer data**, **navigate the file system**, and **request resource slices** to perform heavy duty computing.

:::warning
**For data transfers (e.g., backups or downloading datasets), please use the login nodes.** The total bandwidth on login nodes is significantly higher—**up to 40 times faster than on compute nodes**.

We recommend using a `screen` or `tmux` session during data transfers to avoid interruptions caused by network disconnections.
:::
