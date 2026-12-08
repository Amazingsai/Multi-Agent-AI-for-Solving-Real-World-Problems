# SMS Spam Detection with Two RNN Agents  
For this project, I wanted to see if two RNNs could work together to catch more spam texts. A spam filter also 
has to be careful about flagging messages that are legitimate. I used two models because they read the same 
message in different ways. The word RNN can pick up phrases like “claim your prize.” The character RNN looks 
at one character at a time, so it can pick up things like unusual spellings and punctuation. I wanted to see if 
that second look would help when the word RNN was unsure. 
