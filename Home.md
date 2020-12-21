Welcome to the Plagiarised-Music-app-c- wiki!

This application is C++ based and its basically a music signature app that prints a flag if there is a match between two songs.

The signature is based on the following approach which is borrowed from the published approach originally used by Shazam. The songs are all in Wave format. The wave consists of a 44, byte header and then the song data, in byte, short int, or int format.  This is contained in the wave file header bits_per_sample. The header lists the number of channels, the frequency, the number of bytes per sample, the number of samples, as well as a number of relevant parameters. The song data is in interleaved format. Specifically, if the file has 3 channels in int format it is stored as:  [sample 1 of channel 1, sample 1 of channel 2, sample 1 of channel 3, sample 2 of channel 1, sample2 of channel 2, sample 2 of channel 3,……].

Each channel of the song is broken into segments of length N=1024. The segments are then transformed to the frequency domain using the a fast fourier transform (FFT).  The index of the Fourier coefficient with the maximum power is stored as an integer (M). The signature of the song is the time ordered string of M values. 

1)	The system must create the signature of all of the songs of clients that Sleezy represents
2)	10 wav files will be supplied as a test library
3)	The system must be able to take a new release and break it into snippets of  5 seconds and create the signature of each of the 5 second snippets. The sampling rate of 44100 samples per seconds means that each signature will have roughly 220 values in it.
4)	The system must then be able to take the signature each of the snippet and slide the signature of each snippet along the signature of each of the songs in the database looking for a match, using a cross correlation function.
5)	If it finds a match it must flag the match and generate a report with the name of the file and the first segment that matches.
