git init                              # Start a new project folder
git add .                             # Get all files ready to save
git commit -m "first commit"          # Save snapshot #1
git add .                             # Get files ready again
git commit -m "second commit"         # Save snapshot #2
git add .                             # Get files ready again
git commit -m "third commit"          # Save snapshot #3
git checkout -b feature-branch        # Make a copy to work on something new
git add .                             # Get files ready in the copy
git commit -m "awesome feature"       # Save the new thing in the copy
git checkout main                     # Go back to the main project
git add .                             # Get files ready in main project
git commit -m "fourth commit"         # Save snapshot #4 in main
git merge feature-branch              # Mix the copy back into the main project
