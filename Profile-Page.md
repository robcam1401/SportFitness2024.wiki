## Overview
The Profile widget is a Flutter widget designed to display a user's profile information, including their profile picture, name, bio, follower and following counts, as well as a tabbed view for displaying different sections such as a feed and services offered. This widget is intended to be used within a Flutter application for showcasing user profiles, particularly in contexts related to coaching or service provision.

## Usage
To use the Profile widget in your Flutter application, follow these steps:

#Import the necessary dependencies:
dart
Copy code
import 'package:flutter/material.dart';
import 'lesson_booking_page.dart'; 

##Features
Profile Picture: Displays the user's profile picture.
Name and Bio: Shows the user's name and a short bio.
Follower and Following Counts: Displays the number of followers and following count for the user.
Tabbed View: Utilizes tabs to switch between different sections, such as a feed and services offered.
Feed Tab: Displays a scrollable feed of posts.
Services Tab: Lists various services offered by the user, each with selectable resources.
Props
The Profile widget does not accept any props directly.

## Child Components
PostWidget: A reusable component for displaying individual posts in the feed.
Service: Represents a service offered by the user.
Resource: Represents a resource related to a service, such as a lesson or analysis session.
Appointment: Represents an appointment booked by a user.


<img width="853" alt="Screenshot 2024-02-26 at 2 27 45 PM" src="https://github.com/robcam1401/SportFitness2024/assets/103265502/fc73047a-1c53-471b-8ab4-49a0b1869fd5">

