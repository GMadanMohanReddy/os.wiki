lottery
import random
def register_people(total_people):
 return list(range(1, total_people + 1))
def generate_schedules(registered_people, venue_capacity):
 random.shuffle(registered_people) # Shuffle the list randomly
 num_schedules = (len(registered_people) - 1) // venue_capacity + 1
 schedules = [registered_people[i * venue_capacity : (i + 1) * venue_capacity] for i in range(num_schedules)]
 return schedules
# Step 1: Registration Process
total_people = int(input("Enter the total number of people interested in attending the event: "))
registered_people = register_people(total_people)
# Step 2: Event Capacity Determination
venue_capacity = int(input("Enter the capacity of the venue: "))
# Step 3: Generate Schedules
schedules = generate_schedules(registered_people, venue_capacity)
# Step 4: Schedule Results Announcement
for i, schedule in enumerate(schedules):
 print(f"Schedule {i + 1}:")
 for attendee in schedule:
 print(f"- Attendee {attendee}")
 print()

file management 
import os
def create_directory(directory_name):
 try:
 os.mkdir(directory_name)
 print(f"Directory '{directory_name}' created successfully.")
 except FileExistsError:
 print(f"Directory '{directory_name}' already exists.")
def create_file(file_name):
 try:
 with open(file_name, 'w'):
 pass
 print(f"File '{file_name}' created successfully.")
 except FileExistsError:
 print(f"File '{file_name}' already exists.")
def open_directory(directory_name):
 try:
 os.chdir(directory_name)
 print(f"Opened directory '{directory_name}'.")
 except FileNotFoundError:
 print(f"Directory '{directory_name}' not found.")
def open_file(file_name):
 try:
 with open(file_name, 'r') as file:
 content = file.read()
 print(f"Contents of '{file_name}':\n{content}")
 except FileNotFoundError:
 print(f"File '{file_name}' not found.")
def delete_directory(directory_name):
 try:
 os.rmdir(directory_name)
 print(f"Directory '{directory_name}' deleted successfully.")
 except FileNotFoundError:
 print(f"Directory '{directory_name}' not found.")
 except OSError:
 print(f"Directory '{directory_name}' is not empty. Delete its contents first.")
def delete_file(file_name):
 try:
 os.remove(file_name)
 print(f"File '{file_name}' deleted successfully.")
 except FileNotFoundError:
 print(f"File '{file_name}' not found.")
def rename_directory(old_name, new_name):
 try:
 os.rename(old_name, new_name)
 print(f"Directory '{old_name}' renamed to '{new_name}' successfully.")
 except FileNotFoundError:
 print(f"Directory '{old_name}' not found.")
def rename_file(old_name, new_name):
 try:
 os.rename(old_name, new_name)
 print(f"File '{old_name}' renamed to '{new_name}' successfully.")
 except FileNotFoundError:
 print(f"File '{old_name}' not found.")
def move_file(source_file, destination_directory):
 try:
 os.rename(source_file, os.path.join(destination_directory, os.path.basename(source_file)))
 print(f"File '{source_file}' moved to '{destination_directory}' successfully.")
 except FileNotFoundError:
 print(f"File '{source_file}' not found.")
 except NotADirectoryError:
 print(f"Destination '{destination_directory}' is not a valid directory.")
# Example usage
if _name_ == "_main_":
 create_directory("docs")
 create_file("example.txt")
 open_directory("docs")
 open_file("example.txt")
 rename_directory("docs", "documents")
 rename_file("example.txt", "sample.txt")
 move_file("sample.txt", "documents")
 delete_file("sample.txt")
 delete_directory("documents")
