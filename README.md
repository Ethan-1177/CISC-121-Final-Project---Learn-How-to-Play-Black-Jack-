Blackjack Simulator

Demo Video: https://drive.google.com/file/d/1xHSHl1cbF6EOIqLPteU2zB7t-Iv0hrem/view?usp=sharing, I will also uplaod it to the repository. 

Project Description:

Blackjack: The Ultimate Simulator is an interactive Blackjack application developed using Python and Gradio.

The project combines a playable Blackjack game with educational features designed to help users understand Blackjack strategy, probability, and card counting.

Users can play simulated Blackjack hands, practise different strategies, track their performance, and learn how the composition of the remaining deck can influence decision-making.

The application includes three different game modes, an interactive interface, a card-counting system, and a strategy assistant.

Features

1. Interactive Blackjack Game

* Play simulated Blackjack against a dealer.
* Draw additional cards using Hit.
* End your turn using Stand.
* Split matching starting cards into two separate hands.
* Automatically calculate hand values, including the changing value of Aces.
* Automatically determine round results, including wins, losses, draws, and Blackjacks.

2. Three Game Modes

Learning Mode

* Provides real-time strategy recommendations.
* Displays the running count and true count.
* Explains how card counting can influence decision-making.
* Provides educational information based on the player’s hand and dealer’s visible card.

Blackjack Mode

* Provides a standard Blackjack playing experience.
* Displays the running count and true count.
* Removes the additional strategy explanations to allow users to make their own decisions.

Challenge Mode

* Hides the card count during gameplay.
* Challenges users to keep track of the cards themselves.
* Reveals the count after a losing round.

3. Card Counting System

* Uses the Hi-Lo card counting system.
* Tracks the running count as cards become visible.
* Calculates the true count based on the estimated number of decks remaining.
* Explains whether the remaining cards are more favourable to the player or dealer.

4. Strategy Assistant

* Provides recommendations based on the player’s hand and dealer’s visible card.
* Explains when hitting or standing may be preferable.
* Shows how the running count and true count relate to strategic decisions.

5. Player Statistics

* Tracks the number of completed rounds.
* Records wins, losses, and draws.
* Updates statistics throughout gameplay.

6. Custom Interface

* Built using Python and Gradio.
* Includes custom CSS styling.
* Features an interactive game table, card displays, statistics panels, and educational sections.

Technologies Used

* Python: Main programming language used for the game logic and application functionality.
* Gradio: Used to build the interactive graphical interface.
* HTML: Used to structure the game displays and information panels.
* CSS: Used to customize the application’s appearance.
* Random: Used to shuffle and generate cards.
* Copy: Used to manage game state without unintentionally modifying previous states.

Installation

1. Clone or download this repository.
2. Open a terminal in the project folder.
3. Install the required dependencies:
  pip install -r requirements.txt

Running the Application

Once the dependencies have been installed, run:
  python app.py
  Gradio will generate a local URL in the terminal. Open this URL in your browser to access the Blackjack simulator.
  
Lessons Learned

Developing this project helped me improve my Python programming skills and gain experience building an interactive application.

Some of the main things I learned include:

* Managing Application State: Learning how to store and update game information, including player hands, dealer cards, statistics, and game modes.
* Debugging: Identifying and fixing problems with interactive features, particularly when implementing more complicated actions such as splitting hands.
* Building Interactive Interfaces: Using Gradio, HTML, and CSS to create an application that users can interact with through a browser.
* Conditional Logic: Applying Python logic to determine game outcomes, calculate hand values, and manage different game scenarios.
* Probability and Mathematics: Understanding how card values, running counts, true counts, and the composition of the remaining deck relate to Blackjack strategy.
* Program Organization: Breaking the application into separate functions to make the code easier to understand, maintain, and improve.

Opportunities for Future Improvement

There are several opportunities to expand and improve the application in the future:

* Improved Strategy Assistant: Expand the current strategy recommendations to include more advanced Blackjack strategies and decision-making explanations.
* Additional Statistics: Introduce more detailed statistics, including win percentages, performance over time, and tracking results across multiple sessions.
* Improved Interface: Further develop the visual design, card animations, and overall user experience.
* Expanded Game Functionality: Introduce additional Blackjack rules and customization options.
* Enhanced Learning Features: Add interactive lessons, probability explanations, and practice challenges to help users better understand the mathematics behind Blackjack.
* Improved Code Organization: Separate the game logic, interface, and styling into different files as the project grows.

Wins

One of my biggest accomplishments was developing a fully interactive Blackjack application that combines gameplay with educational features.

I am particularly proud of:

* Successfully building a functioning Blackjack simulator using Python.
* Implementing more complicated game mechanics, particularly splitting hands and managing multiple hands during a round.
* Developing a working Hi-Lo card-counting system that calculates both running and true counts.
* Creating three separate game modes to provide different playing and learning experiences.
* Building a strategy assistant that connects Blackjack decisions with probability and card counting.
* Developing a custom interface using Gradio, HTML, and CSS.

Most importantly, I am proud of taking a basic idea and developing it into a more complete application with both interactive and educational features.
