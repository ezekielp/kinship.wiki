For the app's core functionality, we will use the MERN stack of MongoDB, Express, React-Redux and Node.js. Over and above the main CRUD capabilities of the app, the main technical challenge we plan to tackle is scraping social media sites. We will likely use a Ruby library to parse HTML and CSS for this task, such as Nokogiri.

### Back-end: MongoDB, Express, Axios, and Node.js

Our back-end will use the Node.js JavaScript runtime paired with the Express web framework, the Axios HTTP client, and the NoSQL database MongoDB. This combination of tools will allow us to use JavaScript as our main development language on both the back-end and the front-end.

MongoDB will also provide us helpful flexibility for our database structure. Users' friend profiles will each have a different set of information fields, making a NoSQL structure well-suited to our app.

Technical challenges:
* Implementing an effective search function using MongoDB's query language

### Front-end: React and Redux

We will use React and Redux to handle our front-end UI components and state management. These two powerful libraries will allow us to quickly build out our core CRUD functionality.

Technical challenges:
* Structuring our front-end state given NoSQL database entries containing different sets of information fields

### Web-scraping: Nokogiri, other Ruby and/or JavaScript tools

Scraping social media sites for information to pre-fill friend profiles will pose a particular challenge. We will need to research and learn how to use a scraping library, as well as study the structure of the social media sites we want to scrape, to complete this feature.