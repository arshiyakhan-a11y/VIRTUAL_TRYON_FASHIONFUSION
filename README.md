# 👗 Fashion Fusion – AI-Based Fashion Recommendation System

Fashion Fusion is an AI-powered fashion application designed to help users discover outfits, explore color combinations, personalize recommendations, and preview clothing through a **virtual try-on** experience.

The mobile app is built with **Flutter**. Users can create a profile and set fashion preferences such as style, favorite colors, body shape, size, height, and occasion to support personalized outfit discovery.

## ✨ Key Features

- **Virtual Try-On:** Preview a selected garment on a user photo.
- **Color Hunt:** Explore color palettes and discover complementary outfit color combinations.
- **Personalized Outfit Recommendations:** Suggest outfits based on user profile and fashion preferences.
- **Outfit Ranking:** Rank candidate outfits by relevance to the user's preferences and color compatibility.
- **AI Outfit Suggestions:** Conversational fashion suggestions based on user preferences.
- **Order & Purchase Recommendations:** Browse suggested products and continue to product/order pages.
- **AI Fashion Generator:** Generate fashion design concepts from a text description.
- **AI Design Gallery:** View saved AI-generated designs by category.

## 🧠 Recommendation & Matching Methods

The project focuses on color matching, ranking, and personalization. The recommendation workflow uses:

- **TF-IDF** – represents text such as outfit descriptions and preference terms as weighted features.
- **Cosine Similarity** – compares outfit and preference vectors to estimate textual similarity.
- **Semantic Matching** – helps match related fashion terms and descriptions.
- **Fuzzy Matching** – handles approximate text matches and variations in user-entered terms.

These methods support outfit matching and ranking; they are distinct from the image-based virtual try-on feature.

## 🛠️ Technology

- **Mobile frontend:** Flutter
- **AI outfit assistance:** GPT-4 (as described in the project overview)
- **Text-to-fashion design:** DALL·E 3 (as described in the project overview)
- **Recommendation focus:** Text Mining and Information Retrieval (IR)

> The supplied project overview describes the Flutter app, GPT-4 outfit suggestions, DALL·E 3 design generation, user-photo virtual try-on, color tools, and order/feedback features.

## 🖼️ Project Screenshots

The screenshots below were extracted from the supplied Fashion Fusion project PDF. They cover the Fashion Fusion section only; the separate ADS Diagnosis Chatbot pages are not included.

### App entry and onboarding

![Splash screen](assets/splash-screen.jpeg)

![Authentication sign-up](assets/authentication-signup.jpeg)

![Authentication login](assets/authentication-login.jpeg)

![Onboarding sliders](assets/onboarding-sliders.jpeg)

### Home and personalization

![Home page](assets/home-page.jpeg)

![Self preferences](assets/self-preferences-gender-style-color-weather.jpeg)

![Additional self preferences](assets/self-preferences-body-shape-size-height-occasion.jpeg)

### Virtual try-on and color matching

![Virtual try-on example](assets/virtual-tryon-example.jpeg)

![Color Hunt module](assets/color-hunt-module.jpeg)

### Shopping and AI design

![Order and purchase module](assets/order-and-purchase-module.jpeg)

![AI fashion generator](assets/ai-fashion-generator.jpeg)

![AI design gallery](assets/ai-design-gallery.jpeg)

### Outfit suggestions

![AI outfit suggestion](assets/ai-outfit-suggestion.jpeg)

## 🎯 Project Focus

**Color matching, outfit ranking, and user personalization** are the core recommendation goals. Virtual try-on adds a visual preview step to the fashion discovery experience, while order and purchase recommendations help users move from outfit discovery toward shopping.

## 📦 Repository Assets

All extracted Fashion Fusion screenshots are included in the [`assets/`](assets/) folder. The ZIP archive contains this README and the complete screenshot set, ready to upload to a GitHub repository.

## 🚀 Add to GitHub

1. Extract `Fashion-Fusion-GitHub.zip`.
2. Upload the `README.md` file and `assets/` folder to your repository root.
3. Commit and push the files.
4. GitHub will render this README and its relative screenshot links automatically.
