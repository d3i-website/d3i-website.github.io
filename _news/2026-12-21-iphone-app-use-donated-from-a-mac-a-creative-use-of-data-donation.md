---
title: 'iPhone app use, donated from a Mac: A creative use of data donation'
date: 2026-12-21
summary: |-
  How do people really use their devices? For researchers, that is surprisingly hard to find out. Access to the underlying data on digital technology use remains limited, and Apple makes it harder still: Apple does not let iPhone apps record what happens in other apps, so studying how people use their devices is not easy.

  Matti Vuorre and David Vandemeulebroucke of Tilburg University found a creative way around it. Their participants donate a log that is already on their Mac, and that log covers their iPhone too. We built the donation flow for it, based on a method developed by Marijn Martens and Kyle Van Gaeveren of Ghent University.
image: /assets/images/illustrations/file-sync.svg
image_alt: ''
external_url: ''
layout: page
---

How do people really use their devices? For researchers, that is surprisingly hard to find out. Access to the underlying data on digital technology use remains limited, and Apple makes it harder still: Apple does not let iPhone apps record what happens in other apps, so studying how people use their devices is not easy.

Matti Vuorre and David Vandemeulebroucke of Tilburg University found a creative way around it. Their participants donate a log that is already on their Mac, and that log covers their iPhone too. We built the donation flow for it, based on a method developed by Marijn Martens and Kyle Van Gaeveren of Ghent University. 

## The trick: a Mac that sees your iPhone

Many data donation studies start with a data package that users download from a platform such as Instagram or TikTok. With iPhones and other Apple products, that route is closed: Apple leaves detailed app use out of the data people can request. But there is a way in. When Screen Time is shared between devices, a Mac keeps a record of which app is in use on both the Mac and the iPhone.

Martens and Van Gaeveren described how to collect these files through data donation in [Behavior Research Methods](https://doi.org/10.3758/s13428-026-03065-2). They also released [ASTER](https://github.com/kvgaever/ASTER-Apple_Screen_Time_ExploreR), an open-source tool that researchers can use to turn the donated files into usable tables. We moved that step into the participant’s browser, which makes researchers’ access to this data vastly simpler. The raw files stay on the participant’s computer, and during the donation process participants can remove anything they do not want to share.

## Five steps for participants

With our donation flow, it is easy for participants to donate their data to researchers:

1.       Switch on "Share Across Devices" in the Screen Time settings of both iPhone and Mac, at the start of the study.
2.       Use both devices as usual. In the Tilburg study this lasts at least a week, until the participant is asked to donate their data.
3.       Collect two items from the \~/Library/Biome folder on the Mac: the file sync.db and a zip of the folder App.InFocus.
4.       Select both on the donation page, which turns them into a readable table.
5.       Review the table, delete rows if needed, and choose whether to donate.

## What researchers get

The result is one table per participant, with a row for every time an app came into or went out of focus. Here is a simplified example, using made-up data:

| **Time (UTC)** | **Opened (1) / closed (0)** | **App** | **Device type** |
| 2026-11-03 08:14:02 | 1 | net.whatsapp.WhatsApp | 2 (iPhone) |
| 2026-11-03 08:14:49 | 0 | net.whatsapp.WhatsApp | 2 (iPhone) |
| 2026-11-03 08:15:02 | 1 | com.apple.Safari | 4 (Mac) |
| 2026-11-03 08:20:42 | 0 | com.apple.Safari | 4 (Mac) |

From this, researchers can work out how long apps are used, and how use moves between apps and between phones and computers. What the table does not show is what someone read, typed or watched.

**Before you start:** participants need a Mac and an iPhone linked to the same Apple ID, running at least macOS 26 and iOS 26, and the files go back 28 days at most. Apple can change how it stores these data, so test the flow shortly before data collection.

## Bigger than data donation as we know it

The same steps work for other files on a participant’s device: read the file locally, show what is in it, and let the participant decide. They also fit other research designs. Here, the donation is one measurement within a lab study. So what other data are sitting on your participants’ devices?

Try the [demo](https://d3i-infra.github.io/activitywatch-tiu-2026/) or look at the [code on GitHub](https://github.com/d3i-infra/activitywatch-tiu-2026). Do you have an idea for your own study? Email us at [DataDonation@uu.nl](mailto:DataDonation@uu.nl).
