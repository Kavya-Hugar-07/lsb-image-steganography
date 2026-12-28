# LSB Image Steganography

A C program that hides a text file inside a BMP image and extracts it again. It stores the data in the least significant bit of each image byte, so the picture looks the same.

## How it works

```text
secret.txt ----+
               |
               +--> encode --> stego.bmp --> decode --> hidden text
               |
beautiful.bmp -+
```

## Project structure

```text
lsb-image-steganography/
├── test_encode.c    Main program and argument handling
├── encode.c         Hides the secret file in the image
├── encode.h         Encoding structure and declarations
├── decode.c         Extracts the hidden file
├── decode.h         Decoding structure and declarations
├── common.h         Magic string constant
├── types.h          Shared types
├── beautiful.bmp    Sample source image
├── secret.txt       Sample secret text
├── stego.bmp        Sample image with the hidden text
├── output.txt       Sample decoded text
└── README.md
```

## Build and run

```bash
gcc test_encode.c encode.c decode.c -o stego

./stego -e beautiful.bmp secret.txt stego.bmp
./stego -d stego.bmp result
```

Both commands ask for a magic string, for example `#*`. Use the same one to decode. Give the output name without an extension: `result` is saved as `result.txt`.

## Terminal preview

```text
You choosed encoding
.bmp found
.txt found
stego.bmp found
Read and validate is successful
<------ Started Encoding ------>
All files opened successfully
Enter magic string: #*
Check-capacity successful
Header bytes copied successfully
Magic string encoded successfully
Secret file extension size encoded successfully
Secret file extension encoded successfully
Secret file size encoded successfully
Secret file data encoded successfully
Remaining image data copied successfully
Encoding is successful
```

## Author

Kavya S Hugar
