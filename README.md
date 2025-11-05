import java.io.*;
import java.net.*;
import java.util.concurrent.*;

public class TCPServer {
    private final int port;
    private final ExecutorService pool;

    public TCPServer(int port, int maxClients) {
        this.port = port;
        this.pool = Executors.newFixedThreadPool(maxClients);
    }

    public void start() throws IOException {
        try (ServerSocket serverSocket = new ServerSocket(port)) {
            System.out.println("TCPServer listening on port " + port);
            while (!Thread.currentThread().isInterrupted()) {
                Socket clientSocket = serverSocket.accept();
                pool.submit(new ClientHandler(clientSocket));
            }
        } finally {
            pool.shutdown();
        }
    }

    private static class ClientHandler implements Runnable {
        private final Socket socket;

        ClientHandler(Socket socket) { this.socket = socket; }

        @Override
        public void run() {
            System.out.println("Connected: " + socket.getRemoteSocketAddress());
            try (
                BufferedReader in = new BufferedReader(new InputStreamReader(socket.getInputStream()));
                BufferedWriter out = new BufferedWriter(new OutputStreamWriter(socket.getOutputStream()))
            ) {
                String line;
                while ((line = in.readLine()) != null) {
                    System.out.println("From " + socket.getRemoteSocketAddress() + ": " + line);
                    out.write("Echo: " + line);
                    out.newLine();
                    out.flush();
                }
            } catch (IOException e) {
                System.err.println("IO error with " + socket.getRemoteSocketAddress() + ": " + e.getMessage());
            } finally {
                try { socket.close(); } catch (IOException ignored) {}
                System.out.println("Disconnected: " + socket.getRemoteSocketAddress());
            }
        }
    }

    public static void main(String[] args) throws IOException {
        int port = 5000;
        int maxClients = 50;
        if (args.length >= 1) port = Integer.parseInt(args[0]);
        if (args.length >= 2) maxClients = Integer.parseInt(args[1]);
        new TCPServer(port, maxClients).start();
    }
}


Client

import java.io.*;
import java.net.*;

public class TCPClient {
    public static void main(String[] args) {
        String host = "localhost";
        int port = 5000;
        if (args.length >= 1) host = args[0];
        if (args.length >= 2) port = Integer.parseInt(args[1]);

        try (Socket socket = new Socket(host, port);
             BufferedReader console = new BufferedReader(new InputStreamReader(System.in));
             BufferedReader in = new BufferedReader(new InputStreamReader(socket.getInputStream()));
             BufferedWriter out = new BufferedWriter(new OutputStreamWriter(socket.getOutputStream()))
        ) {
            System.out.println("Connected to " + host + ":" + port);
            System.out.println("Type messages, Ctrl+C to quit.");
            String input;
            while ((input = console.readLine()) != null) {
                out.write(input);
                out.newLine();
                out.flush();
                String resp = in.readLine();
                System.out.println("Server replied: " + resp);
            }
