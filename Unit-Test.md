### Python `unittest` Framework

[Python Unit Test Module](https://docs.python.org/3/library/unittest.html)

The **`unittest`** framework in Python is designed for unit testing and was originally inspired by **JUnit**. It has a similar structure to major testing frameworks in other languages and supports:

- Test automation  
- Sharing of setup and teardown code for tests  
- Aggregation of tests into collections  
- Independence from the reporting framework  

### Core Concepts

### Test Fixture
A **test fixture** represents the preparation needed to run one or more tests, along with any associated cleanup actions. This may involve:

- Creating temporary or proxy databases  
- Setting up directories  
- Starting server processes  

### Test Case
A **test case** is the individual unit of testing. It checks for a specific response to a particular set of inputs. Python's `unittest` provides the `TestCase` base class to create new test cases.

### Test Runner
A **test runner** is a component that orchestrates the execution of tests and provides the results.

### FastAPI Application Unit Tests

This repository contains unit tests for authentication, course management, and student functionality in a FastAPI application using **`unittest`** and **TestClient**.


## `tests/test_auth.py`

Tests **user registration** and **login**.

```
python
import unittest
from fastapi.testclient import TestClient
from app.main import app
from app.models.database import Base
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker
from fastapi import Depends
from app.models.database import get_db

# ---- Setup in-memory test DB ----
SQLALCHEMY_TEST_URL = "sqlite:///:memory:"
engine = create_engine(SQLALCHEMY_TEST_URL, connect_args={"check_same_thread": False})
TestingSessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)
Base.metadata.create_all(bind=engine)

def override_get_db():
    db = TestingSessionLocal()
    try:
        yield db
    finally:
        db.close()

app.dependency_overrides[get_db] = override_get_db
client = TestClient(app)

class TestAuth(unittest.TestCase):

    def test_register_student(self):
        response = client.post("/auth/register", json={
            "username": "john",
            "email": "john@example.com",
            "password": "123",
            "phone": "12345",
            "address": "Dhaka",
            "role": "student",
            "name": "John Doe"
        })
        self.assertEqual(response.status_code, 201)
        data = response.json()
        self.assertEqual(data["username"], "john")
        self.assertEqual(data["role"], "student")

    def test_login(self):
        # Register user
        client.post("/auth/register", json={
            "username": "mike",
            "email": "mike@example.com",
            "password": "123",
            "phone": "999",
            "address": "Dhaka",
            "role": "student",
            "name": "Mike"
        })
        # Login
        response = client.post("/auth/login", json={
            "username": "mike",
            "password": "123"
        })
        self.assertEqual(response.status_code, 200)
        self.assertEqual(response.json()["username"], "mike")

if __name__ == "__main__":
    unittest.main()

```

## tests/test_course_admin.py

Tests admin course CRUD and grade submission.

```
import unittest
from fastapi.testclient import TestClient
from app.main import app
from app.models.database import Base
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker
from fastapi import Depends
from app.models.database import get_db

# Setup test DB
SQLALCHEMY_TEST_URL = "sqlite:///:memory:"
engine = create_engine(SQLALCHEMY_TEST_URL, connect_args={"check_same_thread": False})
TestingSessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)
Base.metadata.create_all(bind=engine)

def override_get_db():
    db = TestingSessionLocal()
    try:
        yield db
    finally:
        db.close()

app.dependency_overrides[get_db] = override_get_db
client = TestClient(app)

class TestCourseAdmin(unittest.TestCase):

    def setUp(self):
        # Create admin in DB
        client.post("/auth/register", json={
            "username": "admin",
            "email": "admin@mail.com",
            "password": "pass",
            "phone": "000",
            "address": "Dhaka",
            "role": "admin",
            "name": "Admin User"
        })

    def test_create_course(self):
        response = client.post("/courses/", json={
            "admin_id": 1,
            "course_name": "Python",
            "description": "Programming",
            "credits": 3,
            "max_students": 40
        })
        self.assertEqual(response.status_code, 201)
        self.assertEqual(response.json()["course_name"], "Python")

    def test_assign_grade(self):
        # Create student
        client.post("/auth/register", json={
            "username": "stud",
            "email": "stud@mail.com",
            "password": "1",
            "phone": "22",
            "address": "Dhaka",
            "role": "student",
            "name": "Student One"
        })
        # Create course
        client.post("/courses/", json={
            "admin_id": 1,
            "course_name": "Math",
            "description": "Algebra",
            "credits": 3
        })
        # Enroll student
        enroll = client.post("/courses/enroll", json={
            "user_id": 2,
            "course_id": 1
        }).json()
        # Assign Grade
        response = client.post("/courses/assign-grade", json={
            "admin_id": 1,
            "enrollment_id": enroll["enrollment_id"],
            "grade": "A"
        })
        self.assertEqual(response.status_code, 200)
        self.assertEqual(response.json()["message"], "Grade assigned successfully.")

if __name__ == "__main__":
    unittest.main()

```

## tests/test_student.py
Tests enrollment, viewing courses, and grades.

```
import unittest
from fastapi.testclient import TestClient
from app.main import app
from app.models.database import Base
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker
from fastapi import Depends
from app.models.database import get_db

# Setup test DB
SQLALCHEMY_TEST_URL = "sqlite:///:memory:"
engine = create_engine(SQLALCHEMY_TEST_URL, connect_args={"check_same_thread": False})
TestingSessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)
Base.metadata.create_all(bind=engine)

def override_get_db():
    db = TestingSessionLocal()
    try:
        yield db
    finally:
        db.close()

app.dependency_overrides[get_db] = override_get_db
client = TestClient(app)

class TestStudent(unittest.TestCase):

    def setUp(self):
        # Create admin
        client.post("/auth/register", json={
            "username": "admin",
            "email": "admin@mail.com",
            "password": "pass",
            "phone": "00",
            "address": "Dhaka",
            "role": "admin",
            "name": "Admin"
        })
        # Create student
        client.post("/auth/register", json={
            "username": "stu",
            "email": "stu@mail.com",
            "password": "123",
            "phone": "11",
            "address": "Bogra",
            "role": "student",
            "name": "Student A"
        })
        # Create course
        client.post("/courses/", json={
            "admin_id": 1,
            "course_name": "CSE101",
            "description": "Intro",
            "credits": 3
        })

    def test_enroll_and_view(self):
        # Enroll
        enroll = client.post("/courses/enroll", json={
            "user_id": 2,
            "course_id": 1
        })
        self.assertEqual(enroll.status_code, 200)

        # View enrollment list
        view = client.get("/courses/my-enrollments", params={"user_id": 2})
        self.assertEqual(view.status_code, 200)
        self.assertEqual(len(view.json()), 1)

    def test_view_grades(self):
        # Enroll
        enroll = client.post("/courses/enroll", json={
            "user_id": 2,
            "course_id": 1
        }).json()
        # Assign grade
        client.post("/courses/assign-grade", json={
            "admin_id": 1,
            "enrollment_id": enroll["enrollment_id"],
            "grade": "A"
        })
        # View grades
        response = client.get("/courses/grades", params={"user_id": 2})
        self.assertEqual(response.status_code, 200)
        self.assertEqual(response.json()[0]["grade"], "A")

if __name__ == "__main__":
    unittest.main()


```