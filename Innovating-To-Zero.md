# Innovating to Zero

*by: Henri Romel*

Bill Gates did a TED talk about how he's working on solving poverty and global warming and trying to get the cost of resources to 0. 0 may not be attainable, but it should go as far down as possible. The advantage is that it gets done once, then used forever. I wrote some general and specific goals we can use.

# General

**Time Needed to do Work** For the most part, life should be easy. If it's not, try to take the time to make it easy. In an ideal world, we should not need to work more than 40 hours a week. When I do schoolwork, I try to free as much time as possible. I go to lectures and do my assignments, but outside that, I do whatever I feel like doing. That way, when I do get strict deadlines or unexpected new tasks, I already have the free time to rearrange my schedule to get the things done and have fun doing it. Also, in my spare time, I like to learn through online course videos, which makes doing my school work easier, which frees more time.

**API Interface Designing** The design of APIs should be as easy to use as possible. The amount of thinking and prior knowledge required, for someone who doesn't know the structure, should be minimized. A strategy I like for creating APIs is to design the class structure at a high level, write example pseudocode of what the code would like if that design was used, find things which could make the example pseudocode cleaner, then change the class then repeat until you're satisfied. 

**Knowledge Transfer (ie Knowledge Repository)** Ideally, ML and development concepts and should have "one-sheet" summaries that mention prerequisite concepts and are as easy-to-follow and unambiguous as possible. Well-written summaries reduce the amount of time people need to teach concepts to almost zero since they can just link to the summary.

**Time Creating Datasets** If I said, "Give me a good-quality, public-domain Named Entity Recognition," that should be easy. The user should just be able to import a class, initialize it, then use the "download_data(folder_path)" method.

**Time Getting a Parser** for a Dataset Depending on the problem, getting a parser can be hard. You want to be able to read the data into a format that Keras can use. A parser can soak up unnecessary time in terms of interpreting the data format, writing a parser, debugging the code, ...

**Training Process and Hyperparameter Search** Google has AutoML to be able to train models in an effective way since they had the computation power to discover how to do it. We should have a stable optimization procedure which is invariant to number of epochs, batch size, etc. This also saves time doing hyperparameter search.

**Continuous Training Jobs** Ideally, the ML training machines should constantly be doing jobs so it gets the most amount of work done per unit of time.

**Investment Money Utility** Personally, I'd prefer to find good people and pay off debts or give scholarships over investing millions of dollars in a company which may or may not work.

**Improving (Google-style) Technical Writing Skills** I love Google's writing style. It uses simple language and looks so clean. Learning to write this way would make it easier to explain concepts which can help people create one-page summaries for the knowledge repository.

# Specific

**DataSet class**
- allow small datasets to be read as a tuple of numpy arrays

**DataParser class**
- Whenever you have a dataset in file format, write a wrapper class which has the properties (vectorizer, xyw, etc) and the methods (download_files). That way, anyone who wants to use the dataset, can simply import the class and use it (missing files are filled in with the download_files method).

**test_data_stream function**
- takes in a datastream object and runs sanity checks such as take first 10 twice and check if they are the same, take the len twice and compare sizes, check for arrays with only zeroes, etc

**test_model_and_data_stream function**
- Takes in a model and datastream object and does basic sanity check tests. These examples can include checking input, output, and sample weight shapes match up.

**Writing and sharing code snippets** - good, clean code snippets (for say test cases) can accomplish quick knowledge transfer for new employees.

Here are the coding API ideas I had in the fall term: https://github.com/herougo/KnowledgeRepository/wiki/Software-Design-for-Fast-ML-Coding

# Ways AdeptMind has "Innovated to Zero"

Ways we've "innovated to zero": having food delivered, providing scholarships to NLP researchers (budget constraints are pretty much reduced to zero). Also, the AdeptMind search engine itself can be seen as "innovating to zero".