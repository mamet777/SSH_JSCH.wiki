    import java.util.Scanner;
    import java.io.ByteArrayInputStream;
    import java.io.File;
    import java.io.FileNotFoundException;
    import java.io.FileOutputStream;
    import java.io.IOException;
    import java.io.InputStream;
    import java.util.ArrayList;
    import java.util.List;
    import java.util.Properties;
    import java.util.concurrent.TimeUnit;
    import com.jcraft.jsch.*;
    import java.awt.*;
    import javax.swing.*;
 

      public class JSSH {
	
     private static final String user = "UID"; 
     private static final String password = "Psass";

     public static void main(String args[]) throws JSchException, InterruptedException, IOException {
    	JSSH jssh = new JSSH();
    	final Iterable<String> commands = jssh.listOfCommand();

    	// Local class for feeding commands to a pipe in a background thread.
    	class CommandSender
    	implements Runnable {
    	    private final OutputStream target;

    	    IOException exception;

    	    CommandSender(OutputStream target) {
    	        this.target = Objects.requireNonNull(target);
    	    }

    	    @Override
    	    public void run() {
    	        try {
    	            for (String command : commands) {
    	                target.write(command.getBytes());
    	                target.write(10);   // newline
    	                TimeUnit.SECONDS.sleep(3);
    	            }
    	        } catch (IOException e) {
    	            exception = e;
    	        } catch (InterruptedException e) {
    	            System.out.println("Interrupted, exiting prematurely.");
    	        }
    	    }
    	}

    	try (OutputStream log = new BufferedOutputStream(
    	    new FileOutputStream(OUTPUT_FILE))) {

    	    JSch jsch = new JSch();

    	    for (String host : jssh.listOfhost()) {
    	        Session session = jsch.getSession(user, host, 22);
    	        session.setPassword(password);
    	        session.setConfig(getProperties());
    	        session.connect(10 * 1000);

    	        Channel channel = session.openChannel("shell");
    	        channel.setOutputStream(log, true);

    	        try (InputStream commandSource = new PipedInputStream();
    	             OutputStream commandSink = new PipedOutputStream(commandSource)) {

    	            CommandSender sender = new CommandSender(commandSink);
    	            Thread sendThread = new Thread(sender);
    	            sendThread.start();

    	            channel.setInputStream(commandSource);
    	            channel.connect(15 * 1000);

    	            sendThread.join();
    	            if (sender.exception != null) {
    	                throw sender.exception;
    	            }
    	        }

    	        channel.disconnect();
    	        session.disconnect();
    	    }
    	}
    }

    private static Properties getProperties() {
    Properties properties = new Properties();
    properties.put("StrictHostKeyChecking", "no");
    return properties;
    }


    private String[] listOfCommand() throws IOException {
        return new LineBuilder("/Users/mamet/Documents/workspace/JSSH/src/command_file.txt").build();
    }

    private String[] listOfhost() throws IOException {
        return new LineBuilder("/Users/mamet/Documents/workspace/JSSH/src/host_file.txt").build();
    }
    
 
}  
