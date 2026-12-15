# Virtual Try-On – Fashion Fusion AI-Based Fashion Recommendation System

Fashion Fusion is an AI-powered fashion application built with **Flutter** that helps users discover outfits, explore color combinations, personalize fashion recommendations, and virtually try on clothing using their own photos.

The application combines AI-powered outfit suggestions, virtual try-on, color matching, and AI fashion design to provide an interactive and personalized fashion experience.

---

## Features

| Feature | Description |
|---|---|
| **Virtual Try-On** | Preview selected clothing on user-uploaded photos. |
| **Color Hunt** | Explore color palettes and discover complementary outfit combinations. |
| **Self Preferences** | Personalize recommendations using gender, style, favorite color, weather, body shape, size, height, and occasion. |
| **AI Outfit Suggestions** | Receive personalized outfit recommendations using AI. |
| **Outfit Ranking** | Rank outfits based on user preferences and color compatibility. |
| **Order & Purchase** | Explore recommended products and continue to purchasing options. |
| **AI Fashion Generator** | Generate fashion designs from text descriptions. |
| **AI Design Gallery** | Save and browse generated fashion designs by category. |

---

## Recommendation Algorithms

The recommendation system focuses on color matching, text mining, information retrieval, and personalization.

| Algorithm | Purpose |
|---|---|
| **TF-IDF** | Converts outfit descriptions and fashion preferences into weighted text features. |
| **Cosine Similarity** | Measures similarity between user preferences and outfit descriptions. |
| **Semantic Matching** | Identifies related fashion terms and descriptions. |
| **Fuzzy Matching** | Handles spelling variations and approximate user-entered fashion terms. |

These methods support outfit matching, recommendation ranking, and personalization.

---

## Technology Stack

| Component | Technology |
|---|---|
| Mobile Application | Flutter |
| AI Outfit Assistance | GPT-4 |
| AI Fashion Design | DALL·E 3 |
| Recommendation System | TF-IDF, Cosine Similarity |
| Matching Methods | Semantic & Fuzzy Matching |
| Recommendation Domain | Text Mining & Information Retrieval |

---

## Application Screenshots

All application screenshots are available in the `doc/` directory.

### Splash Screen and Authentication

| Splash Screen | Sign Up |
|---|---|
| ![Splash Screen](doc/splash-screen.jpeg) | ![Sign Up](doc/authentication-signup.jpeg) |

| Login | Onboarding |
|---|---|
| ![Login](doc/authentication-login.jpeg) | ![Onboarding](doc/onboarding-sliders.jpeg) |

### Home Page and Self Preferences

| Home Page | Fashion Preferences |
|---|---|
| ![Home Page](doc/home-page.jpeg) | ![Fashion Preferences](doc/self-preferences-gender-style-color-weather.jpeg) |

| Additional Preferences |
|---|
| ![Additional Preferences](doc/self-preferences-body-shape-size-height-occasion.jpeg) |

### Virtual Try-On Module

The virtual try-on module allows users to combine their personal photo with a selected clothing image to preview how the outfit may look.

<p align="center">
  <img src="doc/virtual-tryon-example.jpeg" alt="Virtual Try-On Module" width="85%">
</p>

### Color Hunt Module

Explore different color combinations and create personalized color palettes for outfits.

<p align="center">
  <img src="doc/color-hunt-module.jpeg" alt="Color Hunt Module" width="85%">
</p>

### AI Outfit Suggestions

![AI Outfit Suggestions](doc/ai-outfit-suggestion.jpeg)

### Order and Purchase Module

![Order and Purchase](doc/order-and-purchase-module.jpeg)

### AI Fashion Generator

Generate fashion designs using text prompts and browse the generated results.

![AI Fashion Generator](doc/ai-fashion-generator.jpeg)

### AI Design Gallery

![AI Design Gallery](doc/ai-design-gallery.jpeg)

---

## Project Architecture

The application is developed using Flutter for cross-platform mobile functionality.

The main functional modules include:

```text
Fashion Fusion
│
├── Authentication Module
│
├── Home Page Module
│
├── Self Preference Module
│
├── AI Outfit Suggestion Module
│
├── Virtual Try-On Module
│
├── Color Hunt Module
│
├── Order & Purchase Module
│
├── AI Fashion Generator
│
└── AI Design Gallery
```

---

## Project Focus

The main objective of Fashion Fusion is to improve fashion discovery through:

- Intelligent color-based outfit matching.
- Personalized outfit recommendations.
- Similarity-based outfit ranking.
- AI-powered fashion assistance.
- Interactive virtual clothing previews.

**Core Focus:** Color Matching, Text Mining, Outfit Ranking, Virtual Try-On, and User Personalization.

---

## Repository Structure

```text
Fashion-Fusion/
│
├── README.md
│
└── doc/
    ├── splash-screen.jpeg
    ├── authentication-signup.jpeg
    ├── authentication-login.jpeg
    ├── onboarding-sliders.jpeg
    ├── home-page.jpeg
    ├── self-preferences-gender-style-color-weather.jpeg
    ├── self-preferences-body-shape-size-height-occasion.jpeg
    ├── virtual-tryon-example.jpeg
    ├── color-hunt-module.jpeg
    ├── ai-outfit-suggestion.jpeg
    ├── order-and-purchase-module.jpeg
    ├── ai-fashion-generator.jpeg
    └── ai-design-gallery.jpeg
```

---

## Getting Started

### 1. Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
cd Fashion-Fusion
```

### 2. Install Dependencies

```bash
flutter pub get
```

### 3. Run the Application

```bash
flutter run
```

> Configure the required AI services and credentials according to your application implementation before running AI-powered features.

---

## Future Enhancements

- Improved virtual try-on accuracy.
- More advanced body and outfit compatibility.
- Enhanced personalized fashion recommendations.
- Expanded clothing and color collections.
- Improved AI-based fashion search.

---

**Fashion Fusion – Your Style, Your Way.**
