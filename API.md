# API
Add a new score and name to de high score table.
```c++
 void addHS(const int point, const string name)
```
Return the minimum score of the high score table.
```c++
  void getMin(int &point, string &name)
```
Return the maximum score of the high score table.
```c++
  void getMax(int &point, string &name)
```
Return the cant of scores in high score table.
```c++
  int getCant()
```
This function receive a specific position from the High Score list and give you the name and score of that certain position.
```c++
  bool getScore(const int pos, int & point, string & name)
```
This function clears the whole list
```c++
  void clearScore()
```
This function returns a list which contains all scores from the highscore table.
```c++
 list<int>* getPoints()
```
This function returns a list which contains all names from the highscore table.
```c++
 list<string>* getNames()
```