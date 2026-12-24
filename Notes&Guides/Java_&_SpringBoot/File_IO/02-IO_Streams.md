
# What is I\O streams?
An _I/O Stream_ represents an input source or an output destination.
A stream can represent many different kinds of sources and destinations, including disk files, devices, other programs, and memory arrays.
Also streams support many kinds of data such as simple bytes, characters ,and objects

**Stream** is: a sequence of data that uses input stream to read data from source and output stream to write data to destination

# ByteStreams

ByteStreams is a program uses bytes streaming to perform input and output of 8-bits. 
All byte streams are descended from InputStream and OutputStream.

In this section we gonna focus on the primitive ByteStreaming since most of further techniques and packages depends on byte streaming.

Now we gonna code a class called **ByteStreaming** that streams from source file to a destination file.

so what we gonna code:
1. define a FileInputStream for reading from  a source
2. define a FileOutputStream for writing to a source 
3. assign the reading file source for InputStream
4. assign the writing file destination for OutputStream 
5. surround with try-finally block (it's actually a try-catch but am gonna close the streams anyway if streaming successed or failed ,without throwing an exception)
6. read from source and store in a temp variable
7. write from temp to destination 
8. in finally block: whenever the streaming success or failed it should close both inputStream and outputStream

>TIP: never leave streams open and always close them top prevent resource leak 

code example
```java
import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.IOException;
import java.io.InputStream;
import java.io.OutputStream;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.StandardOpenOption;
import java.util.List;
  
public class FileIO {
	public static void main(String[] args) throws IOException{

		FileIO fileIO = new FileIO();
		fileIO.streamBytes();

}

public void streamBytes()throws IOException{

	//declare input and output streams
	FileInputStream in = null ;
	FileOutputStream out = null ;
  
	try{
	  
		//assign their source and destinations files
		in = new FileInputStream("Xadnu.txt");
		out = new FileOutputStream("output.bin");
		  
		// declare our bytes holder
		int temp ;
		  
		// inputStream will read from file and save in temp . once finish reading the function will return -1
		// which means the source is finished
		while ((temp = in.read()) != -1){
		  
			// write to destination
			out.write(temp);
		}
	  
	}catch(IOException e){
		System.out.println("ERROR: "+e.getMessage());
	  
	}finally{
	  
		if(in != null){
			in.close();
		}
		  
		if (out != null) {
			out.close();
		}
	}
}
```



**streamBytes**  seems like a normal program, but it actually represents a kind of low-level I/O that you should avoid. Since `xanadu.txt` contains character data, the best approach is to use **character streams**, as discussed in the next section. There are also streams for more complicated data types. Byte streams should only be used for the most primitive I/O.

So why talk about byte streams? Because all other stream types are built on byte streams.

# CharacterStreams

previously we performed bytes streaming from a source to a destination file , but we used to stream characters with bytes streaming, now we gonna use CharacterStreaming 

it's the same logic but read this if u r in a hurry:

All character stream classes are descended from `Reader` and `Writer`. As with byte streams, there are character stream classes that specialize in file I/O: `FileReader` and `FileWriter`

**CopyCharacter** will show you the example
```java
import java.io.FileReader;
import java.io.FileWriter;
import java.io.IOException;

public class CopyCharacters {
    public static void main(String[] args) throws IOException {

        FileReader inputStream = null;
        FileWriter outputStream = null;

        try {
            inputStream = new FileReader("xanadu.txt");
            outputStream = new FileWriter("characteroutput.txt");

            int c;
            while ((c = inputStream.read()) != -1) {
                outputStream.write(c);
            }
        } finally {
            if (inputStream != null) {
                inputStream.close();
            }
            if (outputStream != null) {
                outputStream.close();
            }
        }
    }
}
```



# Buffered Streams
https://docs.oracle.com/javase/tutorial/essential/io/buffers.html

previous examples used unbuffered I\O which means each byte needs it's own trip on the OS from being readed to writing and that is expensive and less efficient

so to reduce this overhead we use **buffer** which is a known memory area that inputStreaming reads bytes and save it to this buffer until the buffer fills up then the writer consumes the buffer and writed everything inside it to the destination file.

so to convert a program from using unbuffered stream to buffered , you just gonna modify the constructor invocation to buffered ones. 

using the same example from previous sections:
```java
public void streamBytes()throws IOException{

	
	inputStream = new FileReader("xanadu.txt");
    outputStream = new FileWriter("characteroutput.txt");
    
```

To:
```java
BufferedInputStream in = new BufferedInputStream(new FileInputStream("Xadnu.txt")) ;

BufferedOutputStream out = new BufferedOutputStream(new FileOutputStream("output.txt")) ;
```

and FUALLAH  it's using buffers now , when u debug u gonna see a difference that in this buffered object u gonna see a new content called buffer 

## Flushing buffered stream 
as we learnt before , the system reads bytes into buffer until buffer gets full, then starts writing to destination file but sometimes i dont want the buffer to fill and i want to write immediately so instead i use **Flush**. 
Flush is the method that enforces outputStream to immediately write to file destination
and here's an example:

```java
public class FlushExample {
public static void main(String[] args) {
    try (FileOutputStream fileOut = new FileOutputStream("output.txt");
             
    BufferedOutputStream bufferedOut = new BufferedOutputStream(fileOut)) {

        String text = "Important log entry";
            
		// Data is written to the memory buffer, NOT the file yet
		bufferedOut.write(text.getBytes());

        // Forces the buffer to empty its contents into output.txt right now
        bufferedOut.flush(); 

        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}

```




# Scan and Format
In Java I/O, **scanning and formatting** are ==the two primary ways programs handle human-readable text data==: **scanning** breaks raw text input into distinct pieces (tokens) and parses them into primitive types, while **formatting** converts raw data values into neatly arranged, readable text output. 

## Scanning
https://docs.oracle.com/javase/tutorial/essential/io/scanning.html

## Formatting


