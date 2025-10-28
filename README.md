# mangodb-
# Student Management System 
from pymongo import MongoClient

# Step 1: Connect to MongoDB
client = MongoClient("mongodb://localhost:27017/")
db = client["student_management"]
students = db["students"]

# Step 2: Define functions for CRUD operations
def add_student(roll_no, name, department, year, marks, attendance):
    student = {
        "roll_no": roll_no,
        "name": name,
        "department": department,
        "year": year,
        "marks": marks,
        "attendance": attendance
    }
    students.insert_one(student)
    print(" Student added successfully!")

def view_students():
    print("\n Student Records:")
    for s in students.find():
        print(f"Roll No: {s['roll_no']}, Name: {s['name']}, Dept: {s['department']}, Attendance: {s['attendance']}%")

def update_attendance(roll_no, new_attendance):
    students.update_one({"roll_no": roll_no}, {"$set": {"attendance": new_attendance}})
    print(" Attendance updated successfully!")

def delete_student(roll_no):
    students.delete_one({"roll_no": roll_no})
    print(" Student deleted successfully!")

def find_top_students(min_marks):
    print(f"\n Students with average marks >= {min_marks}")
    for s in students.find():
        avg = sum(s['marks'].values()) / len(s['marks'])
        if avg >= min_marks:
            print(f"{s['name']} ({avg:.2f}%)")

# Step 3: Menu for user interaction
while True:
    print("\n===== Student Management Menu =====")
    print("1. Add Student")
    print("2. View Students")
    print("3. Update Attendance")
    print("4. Delete Student")
    print("5. Find Top Students")
    print("6. Exit")

    choice = input("Enter your choice: ")

    if choice == '1':
        roll = int(input("Enter Roll No: "))
        name = input("Enter Name: ")
        dept = input("Enter Department: ")
        year = int(input("Enter Year: "))
        marks = {
            "math": int(input("Enter Math Marks: ")),
            "science": int(input("Enter Science Marks: ")),
            "english": int(input("Enter English Marks: "))
        }
        att = int(input("Enter Attendance (%): "))
        add_student(roll, name, dept, year, marks, att)

    elif choice == '2':
        view_students()

    elif choice == '3':
        roll = int(input("Enter Roll No to update: "))
        att = int(input("Enter new Attendance: "))
        update_attendance(roll, att)

    elif choice == '4':
        roll = int(input("Enter Roll No to delete: "))
        delete_student(roll)

    elif choice == '5':
        marks = int(input("Enter minimum average marks: "))
        find_top_students(marks)

    elif choice == '6':
        print("Exiting... ")
        break

    else:
        print("Invalid choice! Try again.")
