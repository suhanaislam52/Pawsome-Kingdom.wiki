# Documentation Tool: Sphinx
# What is Sphinx?
Sphinx is a documentation generating tool used for Python based projects. Sphinx transforms reStructuredText files into HTML or PDF. It is quite flexible and it supports automatic code documentation using docstrings.

# 1. Installation Process:

To get started with the documentation tool of your project, you need to
 install the Sphinx. Follow the steps shown in this video to install
 Sphinx. Below is the given link:

LINK : [Install Sphinx Documentation Tool]( https://youtu.be/jyrfgwhOmNQ?si=IyDS-LYsEShkWtAT)


 Steps:
 1.  You can check Sphinx is available or not using the command:
 sphinx-build--version

 2.  You can install the packages by the command:
 pip install-U sphinx


#  2.Using Sphinx:
 After installing Sphinx, follow this video to learn how to generate
 documentation from Python source code.

LINK : [Creating Documentation from Python Docstrings with Sphinx]( https://youtu.be/bwzoDuAnMy8?si=KiZR5njGbTRhHyZP)

Steps:
1. Write docstrings in your Python code

2. Edit the conf.py file located in your Sphinx documentation directory

3. Enable the autodoc extension in your conf.py file

4. Run the documentation

5.  The generated documentation will be found in _build/html directory.

# 3. Source Code Documentation Example:

Steps:
1. Set Up a Sphinx Project using the command :
`sphinx-quickstart
`
2.  Edit the index.rst File. below is given the  screenshot of the code for my index.rst file:
    
![7](https://github.com/user-attachments/assets/69ed2b2a-2b1f-4f56-809f-52a0bd571b97)

3. Create a Python file sample.py . Below is the code and the screenshot.

    # sample.py

def add_numbers(a, b):
    """
    Add two numbers together.

    :param a: First number
    :param b: Second number
    :return: Sum of a and b
    """
    return a + b


![6](https://github.com/user-attachments/assets/de2759da-cd36-4114-a929-8aa6cbef2baf)

4. Build the Documentation using the command : `make html
`

This function takes two integers and calculates the sum of these two integers.

# 4.HTML Documentation:
This is a normal html index file which has been documented using Sphinx
 and this is how it looks like when it is opened in the browser.

![5](https://github.com/user-attachments/assets/1925c1c5-e100-4a86-8eb2-f7a0a6f57253)


# 5.Best Approaches

Follow these steps to ensure your documentation maintains a standard.

1. Be Clear and Concise

2. Use Consistent Formatting

3. Update Documentation Regularly

# Troubleshooting

Common issues you may encounter while using Sphinx include:

1. Missing Packages: Run `pip install -U sphinx`

2. Build Errors: Read the terminal messages if `make html` fails

3. Conf.py Issues: Make sure to save changes to conf.py and rebuild your documentation

# Summary:
This Documentation Tool highlights the key processes to follow while installing and using Sphinx for documentation of your source code. Before starting the documentation process, make sure all the packages are installed properly. We checked Sphinx by trying out a sample code for python to verify if Sphinx was working properly or not. As the documentation process was successful, we can say Sphinx is working properly and we can use it for our project.

# Further Resources:

 To learn more about Sphinx Documentation process , you can visit the
 official webpage of Sphinx documentation using the following link:

 LINK : [Sphinx Documentation](https://www.sphinx-doc.org/en/master/)