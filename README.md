# SanbuCraft · PCL Minecraft Home

A Minecraft-themed custom homepage for Plain Craft Launcher 2 (PCL).

## Files

- `Custom.xaml` — homepage layout
- `version.txt` — current homepage version (`1.0.0`)

## Features

- Native WPF calendar with month navigation and date selection
- Current date/time displayed when the homepage is loaded
- Minecraft official website, official news, support, Wiki and community links
- PCL-native cards, hints, buttons and list items

## Compatibility notes

The XAML uses the PCL controls and namespaces shown in the supplied PCL `Custom.xaml` template. The calendar is the native WPF `Calendar` control.

The date/time text is evaluated when PCL loads the homepage. This XAML-only page does not implement a continuously ticking clock; reload the homepage to refresh it.

## Versioning

When the homepage is updated, increment `version.txt` and publish the corresponding version-check file at the URL configured in PCL's online homepage update settings. This repository does not itself provide a stable mainland-China hosting endpoint or configure PCL's online version-check URL.

## Use

Set PCL's custom homepage source to the raw URL of `Custom.xaml` after arranging suitable hosting. GitHub raw hosting may not be reliably accessible from mainland China, so do not treat this repository URL as a mainland-stable deployment endpoint.
