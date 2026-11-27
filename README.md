 
# English to Yoruba Dictionary
# BHU/26/04/05/0053

yoruba_dictionary = {
    "hello": "Bawo",
    "good morning": "E kaaro",
    "good afternoon": "E kaasan",
    "good evening": "E kurole",
    "thank you": "E se",
    "water": "Omi",
    "food": "Ounje",
    "house": "Ile",
    "book": "Iwe",
    "school": "Ile-iwe",
    "love": "Ife",
    "friend": "Ore",
    "mother": "Iya",
    "father": "Baba",
    "child": "Omo",
    "money": "Owo",
    "market": "Oja",
    "beautiful": "Lewa",
    "come": "Wa",
    "go": "Lo"
}

while True:
    print("\n===== YORUBA DICTIONARY =====")

    word = input("Enter an English word: ").lower().strip()

    if word in yoruba_dictionary:
        print("Yoruba translation:", yoruba_dictionary[word])

    else:
        print("Word not found in the dictionary.")

        add_word = input("Do you want to add this word? (yes/no): ").lower().strip()

        if add_word == "yes":
            translation = input("Enter the Yoruba translation: ")
            yoruba_dictionary[word] = translation
            print("Word successfully added!")

    choice = input("\nDo you want to translate another word? (yes/no): ").lower().strip()

    if choice == "yes":
        continue

    elif choice == "no":
        print("Thank you for using the Yoruba Dictionary!")
        break

    else:
        print("Invalid choice. Program ended.")
        break