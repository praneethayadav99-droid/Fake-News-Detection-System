# Fake-News-Detection-System
#include <stdio.h>
#include <string.h>
#include <ctype.h>

// Function to convert a string to lowercase for case-insensitive comparison
void toLowerCase(char str[]) {
    for (int i = 0; str[i]; i++) {
        str[i] = tolower(str[i]);
    }
}

// Function to check if the news article contains fake news keywords
int containsFakeNewsKeywords(const char *news) {
    // List of common fake news keywords
    const char *fakeKeywords[] = {
        "alien", "unicorn", "miracle", "end of the world", "cure", "conspiracy", "hoax", "secret",
        "unbelievable", "never before seen", "shocking", "breaking news"
    };
    
    for (int i = 0; i < 12; i++) {
        if (strstr(news, fakeKeywords[i]) != NULL) {
            return 1; // Fake news detected
        }
    }
    
    return 0; // No fake news keywords found
}

int main() {
    char newsArticle[1000];

    // Take input for the news headline or content
    printf("Enter the news article: ");
    fgets(newsArticle, sizeof(newsArticle), stdin);
    newsArticle[strcspn(newsArticle, "\n")] = 0;  // Remove newline character from input

    // Convert the input to lowercase for easier matching
    toLowerCase(newsArticle);

    // Check if the news contains fake news keywords
    if (containsFakeNewsKeywords(newsArticle)) {
        printf("This news article is likely FAKE.\n");
    } else {
        printf("This news article is likely REAL.\n");
    }

    return 0;
}
