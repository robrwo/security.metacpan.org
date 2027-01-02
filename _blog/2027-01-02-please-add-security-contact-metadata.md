---
layout: single
published: true
toc: false
title: "How to add security_contact metadata to your distribution"
date: 2026-01-04 08:00:00 +0100
tags: security vulnerability reporting metadata SBOM
author: robrwo
author_profile: true
header:
  overlay_image: /assets/images/header/SJN07813.JPG
  teaser: assets/images/teaser/SJN07813.JPG
  overlay_filter: 0.6
  caption: "Photo credit: [@sjn](https://github.com/sjn)"
---

# How to add security_contact metadata to your distribution

I've started adding security contact information to the resources metadata of my distributions.

For example, the [metadata for Hash::Util::Merge](https://metacpan.org/release/RRWO/Hash-Util-Merge-v0.4.1/source/META.json)
has an `x_security_contact` link to the GitHub Security Advisories page:

   "resources" : {
      "bugtracker" : {
         "web" : "https://github.com/robrwo/Hash-Util-Merge/issues"
      },
      "repository" : {
         "type" : "git",
         "url" : "git://github.com/robrwo/Hash-Util-Merge.git",
         "web" : "https://github.com/robrwo/Hash-Util-Merge"
      },
      "x_security_contact" : "https://github.com/robrwo/Hash-Util-Merge/security/advisories"
   },

This can be used by metadata tools to track security reports should be sent.

[Dist::CycloneDX](https://metacpan.org/pod/Dist::CycloneDX) will already use this information to add a security contact to [SBOM::CycloneDX](https://metacpan.org/pod/SBOM::CycloneDX) components.

If you use Dist::Zilla, you can add it using the [Metadata](https://metacpan.org/pod/Dist::Zilla::Plugin::Metadata) plugin:

    [Metadata]
    resources.x_security_contact = https://github.com/example/reponame/security/advisories

If you use an email address for security reporting, then specify a mailto URL instead:

    [Metadata]
    resources.x_security_contact = mailto:security@example.com
