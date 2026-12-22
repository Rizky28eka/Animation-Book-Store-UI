<div align="right">

**English** · [Bahasa Indonesia](README.id.md)

</div>

# Rakbuku: animated book store app

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)

Rakbuku shows a book store catalogue with motion. A home list of book covers opens into a detail page through a shared transition, so the chosen cover travels from the list to the detail view.

**Product form:** a mobile app for Android and iOS. It is an animation and UI study with sample books, not a store.

## Table of contents

- [Background](#background)
- [Features](#features)
- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Testing](#testing)
- [Status](#status)
- [Getting started](#getting-started)
- [Author](#author)

## Background

A catalogue feels flat when every tap swaps one screen for another. This project practises hero transitions and staged animations in Flutter so that browsing books keeps the user's place in view.

## Features

**Catalogue**
- Home page with a list of books, covers, titles and short blurbs.
- Detail page with the book's description and price.

**Motion**
- Shared cover transition from the list to the detail page.
- Animated entry of the detail content.

## Architecture

```mermaid
flowchart LR
    U["User"] --> S["Flutter screens"]
    S --> W["Shared widgets and theme"]
    S --> D["Sample data in Dart<br/>no back end"]
```

## Tech stack

| Layer | Technology |
| --- | --- |
| Language and framework | Flutter, Dart (SDK `>=3.0.2 <4.0.0`) |

## Testing

No project tests yet. The only test is the counter test that `flutter create` generates, and it does not match this app.

## Status

A UI slicing project for practice and portfolio. Screens run on static sample data: there is no back end, real sign-in or payment, and the code is not production ready.

## Getting started

### Requirements

- Flutter 3.10 or a later 3.x release (Dart SDK `>=3.0.2 <4.0.0`)

### Run

```bash
git clone https://github.com/Rizky28eka/rakbuku.git
cd rakbuku
flutter pub get
flutter run
```

## Author

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
