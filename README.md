# STUDENT-TASK-MANAGER-APP
# STUDENT TASK MANAGEMENT SYSTEM

# Store student tasks in a list
tasks = []


# Function to add a new task
def add_task():
    task = input("Enter your new task: ")

    if task.strip() == "":
        print("Task cannot be empty!")
    else:
        tasks.append({"name": task, "completed": False})
        print("Task added successfully!")


# Function to view all tasks
def view_tasks():
    if len(tasks) == 0:
        print("No tasks available.")
    else:
        print("\nYOUR STUDENT TASKS")

        for number, task in enumerate(tasks, start=1):
            if task["completed"]:
                status = "Completed"
            else:
                status = "Not completed"

            print(number, task["name"], "-", status)


# Function to mark a task as completed
def complete_task():
    view_tasks()

    if len(tasks) > 0:
        try:
            number = int(input("Enter the task number: "))

            if 1 <= number <= len(tasks):
                tasks[number - 1]["completed"] = True
                print("Task marked as completed!")
            else:
                print("Invalid task number.")

        except ValueError:
            print("Please enter a valid number.")


# Function to delete a task
def delete_task():
    view_tasks()

    if len(tasks) > 0:
        try:
            number = int(input("Enter the task number to delete: "))

            if 1 <= number <= len(tasks):
                tasks.pop(number - 1)
                print("Task deleted successfully!")
            else:
                print("Invalid task number.")

        except ValueError:
            print("Please enter a valid number.")


# Main application menu
while True:
    print("\n===== STUDENT TASK MANAGER =====")
    print("1. Add a task")
    print("2. View tasks")
    print("3. Complete a task")
    print("4. Delete a task")
    print("5. Exit")

    choice = input("Choose an option: ")

    if choice == "1":
        add_task()

    elif choice == "2":
        view_tasks()

    elif choice == "3":
        complete_task()

    elif choice == "4":
        delete_task()

    elif choice == "5":
        print("Thank you for using Student Task Manager!")
        break

    else:
        print("Invalid choice. Please try again.")
