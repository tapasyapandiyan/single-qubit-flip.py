import cirq

# I am testing a basic X gate to see a single qubit flip from 0 to 1.
# Setting up one qubit on the grid:
qubit = cirq.GridQubit(0, 0)

# Creating the circuit structure:
circuit = cirq.Circuit()

# Appending the X gate (NOT gate) and measuring the result:
circuit.append(cirq.X(qubit))
circuit.append(cirq.measure(qubit, key='m'))

# Print the visual layout to see if it compiled right
print("Circuit Layout:")
print(circuit)

# Run the simulator 50 times to verify the state flipped to 1
simulator = cirq.Simulator()
results = simulator.run(circuit, repetitions=50)

print("\nResults:")
print(results.histogram(key='m'))