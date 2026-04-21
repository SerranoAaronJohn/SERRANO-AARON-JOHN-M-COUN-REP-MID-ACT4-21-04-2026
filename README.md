class Repeater:
    def repeat(self):
        # Ask the user for a word
        word = input("Enter a word: ")
        # Ask how many times to repeat
        times = int(input("How many times? "))
        
        # Print the word the specified number of times
        for _ in range(times):
            print(word)

# Create an instance of Repeater and call repeat
rep = Repeater()
rep.repeat()
