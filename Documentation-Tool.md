********* Documentation Tool: Sphinx********
***** Introduction****
It converts plain text written in reStructuredText (.rst) or Markdown into HTML, PDF, or ePub files.
Originally built for the Python language, Sphinx can automatically generate documentation directly from Python code, making it perfect for FastAPI backend documentation.
***** Installation Process:****

Run the following commands in the folder you want to create a documentation project.
1.Install Sphinx
pip install sphinx
2.Run sphinx-quickstart.
sphinx-quickstart
3. Generate API docs:
sphinx-apidoc -o demo/docs/
4. Build HTML site: 
make html 

***** source code documentation example:****
*** source code:**


![image alt](https://github.com/fryfahim/my_first_repo/blob/974cc3bb4c4b34a3f72bb9efe6416f9c12e17046/addition.png)
![image alt](https://github.com/fryfahim/my_first_repo/blob/974cc3bb4c4b34a3f72bb9efe6416f9c12e17046/subtraction.png)

*** Html Documentation:**


![image alt](https://github.com/fryfahim/my_first_repo/blob/974cc3bb4c4b34a3f72bb9efe6416f9c12e17046/demo_doc.png)
![image alt](https://github.com/fryfahim/my_first_repo/blob/974cc3bb4c4b34a3f72bb9efe6416f9c12e17046/demo_add.png)
![image alt](https://github.com/fryfahim/my_first_repo/blob/974cc3bb4c4b34a3f72bb9efe6416f9c12e17046/demo_sub.png)


***** Advantages and Disadvantages:****
* Advantages
 1. Automatically generates docs from Python/FastAPI code.
 1. Produces professional, well-structured HTML or PDF output.
 1. Highly customizable with many themes and extensions.
 1. Ideal for large or technical Python projects.
 1. Open-source and widely supported (used by Python, FastAPI, NumPy).

 * Disadvantages
1. Harder to learn for beginners (uses reStructuredText syntax).
1. Setup and configuration can be time-consuming.
1. Requires Python environment (not suitable for non-Python projects).
1. Overkill for small or simple documentation needs.


In summary, Sphinx is best for technical backend and API documentation in Python-based systems, offering power and precision—but with a steeper learning curve.

***

Follow the steps demonstrated in the YouTube video below to understand how to generate documentation from Python source code using the **Sphinx** documentation tool.
[TUTORIAL_LINK](https://youtu.be/fX07G5eUSsY?si=U-g1KsJ2dS0-V-vk)


***
