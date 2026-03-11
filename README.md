from PyPDF2 import PdfWriter #this import pdfwriter form PyPDF2 liabrary
merger=PdfWriter() # merger store pdfwriter
pdfs=[] #this is empty list that stores pdfs
n=int(input("How many pdf do you want to merge:"))# this input ask user how many pdf he or she want to merge
for i in range(0,n): #this is for loop that goes from 0 to n numbers
    name=input(f"Enter the name of the pdf{i+1}:") # this input ask user names of the pdf and i+1 means suppose user say i want to merge 2 pdf so i then become 1 and i+1 is 2, that because of indexing is start form 0.
    pdfs.append(name) #this append names to pdfs list

for pdf in pdfs: #this is a loop for pdf in pdfs list
    merger.append(pdf) #this line say that hey append pdf to merger variable because it have pdfwriter and pdfwriter merge the pdfs

merger.write("Merged pdf.pdf") # this line say to merger that after you complete the merging create merge pdf.pdf file 
merger.close() #this is for close the program..

