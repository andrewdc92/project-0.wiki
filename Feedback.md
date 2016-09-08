## Project 0 Feedback

**Project Workflow**: *1 Area for improvement.* You made 7 commits while working on this project, which is a couple fewer than we would have hoped. Your README doesn't include user stories, etc. You have done a good job beginning to document your project in a README, but it seems like you're still figuring out markdown syntax. Let me know if you'd like to chat through some of the styling and formatting capabilities of markdown.

**Technical Requirements**: *2 meets expectations.* See below for details.

**Creativity**: *2 Meets expectations.* Nice! I like the theme and the 8 bit feel you've given the game.

**Code Quality**: *1.5 Area for growth.* You do have a file called `keystrokes.js` which is fully commented out. Generally, you'd like to delete a file like this rather than having it around in your git repository. You have some indentation that is difficult to read (lines 27-133 in app.js are all indented extra) and some unconventional spacing like line 27 in app.js:

```javascript
function pad ( val ) { return val > 9 ? val : "0" + val; }
```

Individually, stuff like this isn't a problem, but when repeated, it makes the code harder to read. These three lines are repeated in several places and could possibly justify their own function:

```javascript
context.drawImage(bramImage,currX,currY,BRAM_WIDTH,BRAM_HEIGHT,BRAM_START_X,BRAM_START_Y,BRAM_WIDTH*2,BRAM_HEIGHT*2);
declareWinner(BRAM_START_X, BRAM_START_Y);
youLose(BRAM_START_X, BRAM_START_Y);
```

**Deployment**: *2 Meets expectations.* Nice! Deployed on Bit Balloon!

Total: 8.5

### **Technical Requirements**

- [x] Render a game in the browser 
- [X] Include logic for winning & visually display which player won
- [x]  Include separate HTML, CSS, and JavaScript files
- [x] Use native Javascript or jQuery for DOM manipulation
- [x] Be deployed publicly online, where the rest of the world can access it (using a github pages project page or bitballoon).
- [x] Use semantic markup for HTML and CSS (adhere to best practices)
- [x]  Include custom styling to convey the state of the game visually (and differentiate your project from any CSS libraries used)
- [ ] Demonstrate attention to code quality with "clean" (well-indented, appropriately commented, organized) code.
**Feedback:** I only mark this as a growth area because of the comments above in the "code quality section."

### **Commentary**

Overall, a good version of this project. I think that a solid refactor might be a good idea if you'd like for this to be a portfolio project. Polish up the contents of the files so that there isn't extraneous commented out code, clean up the indentation, and make sure to be as DRY (don't repeat yourself) as possible. It'd also be good to figure out some of the details: make the directions on the page a bit clearer, include collision detection so that enemies cause you to "lose", and figure out the role that the timer has in the game. 