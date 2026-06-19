Android Versions App 

This is a simple Android application built using Java that displays a list of Android versions with their official logos. The main focus of this project is to implement a clean UI using a RecyclerView and handle user interactions properly.

 Features , Tasks Implemented:

 1. Core Requirements & Architecture:
List Display (RecyclerView):I used a `RecyclerView` with a `LinearLayoutManager` to display the Android versions in a vertical scrolling list efficiently.
Custom Layout (CardView): I designed the custom item layout using a `CardView` as the root element. Inside it, I used a `ConstraintLayout` to organize the views (`ImageView` for the logo, and two `TextViews` for the code name and version number) so it looks good on different screen sizes.
Data Model: I created the `AndroidVersion` class to represent the structure of each item, holding the image resource ID, code name, and version text together.
Adapter & ViewHolder: I built a custom adapter to bind the data list to the layout. The `ViewHolder` is used to cache the XML views, and `onBindViewHolder` handles setting the actual data (text and images) for each row.

 2. User Interaction & Advanced Tasks:
Item Click Listener:I implemented click handling inside the adapter for each item. When you click any version in the list, a quick `Toast` message appears showing the selected version's name and number (e.g., "You clicked on: Donut").
Sort Button: I added a sort button (`btnSort`) in the main layout. When clicked, it sorts the list alphabetically by the code name using `Collections.sort()` and a custom `Comparator`. Then, it calls `adapter.notifyDataSetChanged()` to update the list on the screen instantly.

  Tech Stack:
Language: Java
UI Components: RecyclerView, CardView, ConstraintLayout, Button, Toast.
Resources:All official Android logos were added and hosted in the `drawable` folder.
