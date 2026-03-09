# Cancer-prediction-using-decision-Tree

install.packages("rpart")
  install.packages("rpart.plot")

  library(rpart)
  library(rpart.plot)
  
  data <- read.csv("C:\\Users\\NITHYA SREE M\\Downloads\\archive (6)\\cancer.csv")
  
  head(data)
  str(data)
  
  
  data$id <- NULL
  data$diagnosis <- as.factor(data$diagnosis)
  
  set.seed(123)
  
  sample_size <- floor(0.7 * nrow(data))
  
  train_index <- sample(seq_len(nrow(data)), size = sample_size)
  
  trainData <- data[train_index, ]
  testData <- data[-train_index, ]
  
  model <- rpart(diagnosis ~ ., data = trainData, method = "class")
  
  rpart.plot(model, type = 2, extra = 104, fallen.leaves = TRUE)
  
  predictions <- predict(model, testData, type = "class")
  
  table(Predicted = predictions, Actual = testData$diagnosis)
  
  accuracy <- mean(predictions == testData$diagnosis)
  print(paste("Accuracy:", accuracy))



        
