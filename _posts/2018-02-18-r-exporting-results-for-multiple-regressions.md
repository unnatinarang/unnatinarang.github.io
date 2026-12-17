---
layout: narang-page
title: "R: Exporting Results for MultiplE Regressions"
date: 2018-02-18
permalink: /blog/r-exporting-results-for-multiple-regressions/
weebly_import: true
show_date: true
---

There isn't an easy way to export messy R output for regressions into a usable table. You're probably okay manually doing this for 1-2 regressions, but what if you have to estimate hundred of models for different Ys (dependent variables). This code allows export of regression results produced from regressing different Ys ('outcome list') on a set of Xs into a usable CSV file. You can flexibly incorporate clustering, fixed effects, etc. as needed in the code.
Happy regressing!
