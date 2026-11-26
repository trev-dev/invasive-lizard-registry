# The Invasive Lizard Registry

We need to build a web service where people may register their invasive lizards
so that they may avoid fines and be held accountable if their invasive lizards
get out of their control

## Business Requirements

- A landing page with basic information about the ILR (Invasive Lizard
  Registry). It should include a login/register button
- A login/registration page where the username is an email and must be unique.
  Passwords should be a one-time code emailed to a user to login with or create
  and login with their account
- If a user has no registered invasive lizards, take them straight to a
  registration form. If they have invasive lizards, take them to a summary page
  of their lizards. Include navigation to take them to their lizards or the
  registration form for a new lizard registration
- A lizard registartion form should include:
  - The lizard's name
  - An image
  - Hatching date
  - Country of Origin (Short, example list)
  - Payment Information for the licensing registration fee
  - A legal disclosure checkbox that you can sign off with that tells the
    registry that you agree to the terms of responsible lizard ownership and are
    prepared to pay your fines if you fail to be a responsible lizard owner
    - The copy can read "I agree to be a responsible lizard owner and will
      submit to the consequences if I am not."
- Feel free to use creative, tongue-in-cheek copy for the Landing page
- The cost to register a lizard should be $4

## Technical Implementation

This project is for demonstration purposes, so we want to keep things simple.

- Use React and the BC Design System for the front-end
- Use a simple express back-end to process the login/registration flows
- SQLite for data storage, including the image BLOBs so we don't have to deal
  with the filesystem for a demo.
- The registration & login flow should be mocked to appear working without
  implementing the moving parts to set up a mail server.
- Typescript is the better choice over JavaScript
- Don't make useless comments
- 2Mb image upload limit
- Use the BC Design System as much as possible. Use the supported components and
  the correct tokens wherever possible.
- While this is just a demo, let's make sure all moving parts/form fields appear
  to work (such as file upload, displaying images, validation, etc)
