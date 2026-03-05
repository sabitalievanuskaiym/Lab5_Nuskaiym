[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/wsswit0V)
# Week 5 Lab — Adaptive Layout

This repository is your **private submission** for the Week 5 Lab.

## 1. Before you begin

Congratulations! In this pathway, you learned how to make your app adaptive by using the `WindowWidthSize` class and the canonical layout. Now it is time to put what you learned into practice.

In this practice set, you will build on the concepts you learned in this pathway by creating a Sports app. The starter app is fully functional for a mobile layout. Your task is to make it adaptive for large screens.

## 2. What you'll build

A Sports app that adapts to a large screen. The finished app looks like the following image:
![1](https://developer.android.com/static/codelabs/basic-android-kotlin-compose-practice-sports-app/img/1ce365f97570965e_856.png)

## 3. Plan to adapt Sports app for large screens

To adapt the Sports app for large screens, you first want to establish the type of layout that best displays the app on large screens.

1. Start reviewing the current layouts available on the compact screen size. There are two screens — namely the list screen, which corresponds to the `SportsList` composable, and the detail screen, which corresponds to the `SportsDetail` composable.

   ![2](https://developer.android.com/static/codelabs/basic-android-kotlin-compose-practice-sports-app/img/87ecbf0695393421_856.png)
   ![3](https://developer.android.com/static/codelabs/basic-android-kotlin-compose-practice-sports-app/img/6021d2078a2225ad_856.png)
2. Review [the canonical layout](https://m3.material.io/foundations/adaptive-design/canonical-layouts) to determine the layout that best fits the Sports app use case.
3. Sketch out a possible expanded screen layout. Use either a simple visual design software or a piece of paper to visualize how the screens fit together in the expanded layout.
   ![4](https://developer.android.com/static/codelabs/basic-android-kotlin-compose-practice-sports-app/img/bb59e5ec7da56f7a_856.png)

## 4. Create the expanded screen in code

Now that you have a clear view of how the expanded layout looks, let's translate that into code.

1. Create a composable for the expanded screen that shows both the list and the details screen. You can name it `SportsListAndDetails` and place it in the `SportsScreens.kt` file.
2. Create a composable preview to simplify verification of the UI for the `SportsListAndDetails` composable.
   ![5](https://developer.android.com/static/codelabs/basic-android-kotlin-compose-practice-sports-app/img/678504d0ec535896_856.png)
3. Ensure that the back button behavior is appropriate for the expanded screen. When the user presses the back button, you want them to exit the app when the main screen appears. You can change this behavior by passing the appropriate lambda to the `SportsDetails` composable. **Hint**: you can have access to the app's `Activity` from `(LocalContext.current as Activity)`.

## 5. Make app change to different layout based on window size

To add the expanded screen composable to the app, complete the following tasks:

1. Add `androidx.compose.material3:material3-window-size-class` to the app's `build.gradle.kts`.
2. Calculate `windowSizeClass` in the `MainActivity` and pass the `widthSizeClass` to the `SportsApp` composable.
3. Create a new directory named `utils` and create a new file name `WindowStateUtils.kt`.
4. Add an `enum` class in `WindowStateUtils` to denote two different `contentType`. You can name them `ListOnly` and `ListAndDetail` types.
5. In the `SportsApp` composable, determine the `contentType`, based on the `widthSizeClass`.
6. Display the `SportsListAndDetails` composable when `contentType` is `ListAndDetail` and keep the previous behavior when the contentType is `ListOnly`.
7. For the `SportsAppBar` composable, change the behavior so that the back button doesn't appear and the app bar shows **Sports** when the screen expands in the list page.
8. Verify the UI and navigation capabilities for both compact and expanded screens using the resizable emulator.
