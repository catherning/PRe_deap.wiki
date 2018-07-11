# Structure of the project:

## deap examples (Folder)
* ant : example of GP, plays with the parameters
* knapsack : example of GA, plays with the parameters

## unsused (Folder) : files that come from [InsiderThreat-StreamReasoningUseCase](https://github.com/raymondino/InsiderThreat-StreamReasoningUseCase)
* globals : initializes global variables
* groundTruth : process the answer files
* multiUsers : process the data by users
* trim

## Main files
The project is using GP to create functions that will generate  anomalous actions by a user. For now, it is using GA to directly generate the sequences.
1. _csv_splitter.py_ : it splits the data from the CERT dataset into smaller files easier to process
2. _users.py_ : it combines the actions from the splitted data into a csv file by user. These files contains all of the actions by one user
3. _GA_dist.py_ : generate a sequence of numbers from 1 to 13. Each number represent an action. It then simulates several runs of GA to create sequences that look like one of the anomalous scenarios. It uses the Cosine distance as fitness function (Damerau-Levenshtein is too slow)
4. _GA_kNN.py_ : First version of GA which would just create the first population individuals. One individual is a sequence of actions, with each important feature.
5. _kNN.py_ : Process the data by user to create "sessions". One session begins with the first action made by one user one day and ends with the last action he did on that day. One session is represented by a feature vector. It uses an Unsupervised kNN to calculate the distance between each session.
6. _GP_attack.py_ : Uses GP to generate functions that creates sequences of anomalous actions. They are evaluated using the DL distance and compared with the attacks from the dataset.