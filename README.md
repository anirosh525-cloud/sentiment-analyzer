🔗Live Project Link 
https://onecompiler.com/python/45bk5qz24
Super! Sentiment Analyzer ku GitHub Repo ready! 👇

📁 Repo Name:
`sentiment-analyzer`

📁 Project Structure:
sentiment-analyzer/
├── main.c
├── README.md
💻 `main.c` - Copy pannidu:
#include <stdio.h>
#include <string.h>

int main() {
    char sentence[200];

    printf("=== Sentiment Analyzer ===\n\n");
    printf("Un sentence ah type pannu:\n");
    printf("Example: I love this movie\n");
    printf("Enter here: ");
    fgets(sentence, sizeof(sentence), stdin);

    // Small letters ah maathurom
    for(int i=0; sentence[i]; i++) {
        if(sentence[i] >= 'A' && sentence[i] <= 'Z')
            sentence[i] += 32;
    }

    printf("\n----------------------------------\n");
    printf("Result:\n");

    if (strstr(sentence, "love") || strstr(sentence, "happy") || strstr(sentence, "good") || strstr(sentence, "super") || strstr(sentence, "best") || strstr(sentence, "amazing")) {
        printf("😊 POSITIVE! - Un sentence la sandhosham irukku!\n");
        printf("Score: 90%% Positive\n");
    }
    else if (strstr(sentence, "sad") || strstr(sentence, "bad") || strstr(sentence, "hate") || strstr(sentence, "angry") || strstr(sentence, "boring") || strstr(sentence, "worst")) {
        printf("😢 NEGATIVE! - Un sentence la kovam / sogam irukku!\n");
        printf("Score: 90%% Negative\n");
    }
    else {
        printf("😐 NEUTRAL! - Un sentence normal ah irukku!\n");
        printf("Score: 50%% Neutral\n");
    }

    printf("----------------------------------\n");
    printf("Made by karthikeyan22072008\n");
    return 0;
}
📄 `README.md` - Copy pannidu:
🔗 Live Project Link
https://onecompiler.com/c/45bd4vhvr

😊 Sentiment Analyzer - In C Language

A simple project to check if a sentence is Happy, Sad or Normal - made in C Language.

👤 Author
karthikeyan22072008

🚀 What is Sentiment Analyzer?
Sentiment Analyzer is a tool that reads a sentence and tells if it is Positive, Negative or Neutral.

Example:
Input: "I love this movie" -> Output: 😊 POSITIVE
Input: "I hate this food" -> Output: 😢 NEGATIVE
Input: "I am going to school" -> Output: 😐 NEUTRAL

📁 Project Structure
sentiment-analyzer/
├── main.c
├── README.md

💻 How to Run
Option 1: Copy main.c > Go to programiz.com/c-programming/online-compiler > Paste > Run
Option 2: gcc main.c -o analyzer && ./analyzer
Option 3: Cxxdroid App la Open panni Run pannu

📚 What You Will Learn
1. What is Sentiment Analysis
2. How AI understands feelings in text
3. How to use strstr() in C
4. How to make a real working project in c