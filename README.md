Advanced Image Steganography Application using LSB Technique

 ---------Overview-------

This project is an advanced Python-based Image Steganography application designed to securely conceal secret text messages within digital images using the Least Significant Bit (LSB) technique. The application emphasizes secure data hiding, ease of use, and real-world applicability by integrating a graphical user interface and email transmission functionality.

---------Project Objectives ---------

- To implement LSB-based image steganography for secure information hiding
- To provide a user-friendly GUI for non-technical users
- To enable secure transmission of stego images through email
- To ensure accurate extraction of hidden messages

------- Key Features -------

- Supports multiple input image formats (JPG, PNG, BMP, JPEG, GIF)
- Hides secret text inside images without visible distortion
- Extracts hidden text from stego PNG images
- Tkinter-based interactive GUI
- Animated background for enhanced user experience
- Email sending functionality using Gmail SMTP
- Automatic conversion of images to PNG format for data integrity

 ----------Steganography Technique Used---------

"Least Significant Bit (LSB) Technique"  
LSB steganography embeds secret data into the least significant bits of pixel values, ensuring minimal visual changes to the image while maintaining message confidentiality.

 ---------Technologies & Tools -----------

- **Programming Language:** Python
- **GUI Framework:** Tkinter
- **Image Processing:** Pillow (PIL)
- **Steganography Library:** Stegano
- **Email Protocol:** SMTP (Gmail)

 ------Project Structure --------------

Image-Steganography-App/
│
├── main.py # Main application file
├── GIF.gif # Animated background
├── image.jpeg # Foreground UI image
├── README.md # Project documentation
├── requirements.txt # Required Python libraries


 ----- Installation-----

1. Clone the repository:
               git clone https://github.com/gnani-create/Image-Steganography-App-.git
2.Navigate to the project directory:
              cd Image-Steganography-App
3.Install required dependencies:
               pip install -r requirements.txt
4.Run the application using:
                python main.py

-------Hide Text & Send Email--------

Select an image
Enter the secret message
Enter sender Gmail address and App Password
Enter receiver email address
Click Hide & Send
Extract Text from Image
Select the stego PNG image
Extract the hidden message

-------- Email Configuration---------

Gmail App Password is required
Enable 2-Step Verification in Gmail
Do not use your real Gmail password
Use a test Gmail account for security








