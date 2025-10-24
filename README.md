# Timesheet Reminder

A single-page web application that displays different messages based on the day of the week and time to remind you about timesheet submissions.

## Features

- **Monday to Wednesday**: Green background with "Not timesheet day" message
- **Thursday**: Yellow background with "You should organise your timesheet" message  
- **Friday before 12PM**: Red background with "You should SEND your timesheet ASAP" message
- **Friday after 12PM**: Black background with cold white text "Send now or else" message
- **Weekend**: Purple background with "You shouldn't work today, relax! It's weekend" message

## How to Deploy on GitHub Pages

1. Create a new repository on GitHub
2. Upload the `index.html` file to the repository
3. Go to repository Settings > Pages
4. Select "Deploy from a branch" and choose "main" branch
5. Your site will be available at `https://yourusername.github.io/repository-name`

## Files

- `index.html` - The main HTML file containing all the logic and styling

The page automatically updates every minute to handle time changes and displays the appropriate message based on the current day and time.
# timesheet-reminder
