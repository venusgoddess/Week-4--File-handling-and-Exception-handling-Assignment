# Week-4--File-handling-and-Exception-handling-Assignment
def modify_file():
    filename = input("Enter the name of the file to read: ")

    try:
        # Try reading the original file
        with open(filename, "r") as file:
            content = file.read()

        # Modify the content (example: convert text to uppercase)
        modified_content = content.upper()

        # Create a new output file
        new_filename = "modified_" + filename

        # Write modified content into the new file
        with open(new_filename, "w") as new_file:
            new_file.write(modified_content)

        print(f"File successfully modified and saved as '{new_filename}'.")

    except FileNotFoundError:
        print("Error: The file does not exist.")

    except PermissionError:
        print("Error: You do not have permission to read this file.")

    except Exception as e:
        print("An unexpected error occurred:", e)


# Run the program
modify_file()
