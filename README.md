import 'package:flutter/material.dart';

void main() => runApp(const NeotechApp());

class NeotechApp extends StatelessWidget {
  const NeotechApp({super.key});
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      home: Scaffold(
        appBar: AppBar(
          title: const Text('NEOTECHWELLNESS.COM'),
          centerTitle: true,
          backgroundColor: Colors.blueAccent,
        ),
        body: Center(
          child: Column(
            mainAxisAlignment: MainAxisAlignment.center,
            children: [
              const Text('Cultura e Salute Libera per Tutti', 
                style: TextStyle(fontSize: 20, fontWeight: FontWeight.bold)),
              const SizedBox(height: 30),
              ElevatedButton(
                onPressed: () {}, 
                child: const Text('Sostieni la Ricerca (PayPal)'),
              ),
            ],
          ),
        ),
      ),
    );
  }
}
