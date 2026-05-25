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

import cirq

# -------------------------------------------------------------------------
# EXPERIMENT: Testing Measurement Repetitions (Shots)
# -------------------------------------------------------------------------
# using a line qubit to see how data changes with more runs
test_q = cirq.LineQubit(0)
rep_circuit = cirq.Circuit()

# put it in a superposition state using Hadarmard gate
rep_circuit.append(cirq.H(test_q))
rep_circuit.append(cirq.measure(test_q, key='result'))

print("--- Repetition Test Circuit ---")
print(rep_circuit)

sim = cirq.Simulator()

# run it with low reps first to see the variance
low_res = sim.run(rep_circuit, repetitions=10)
print("\nLow repetitions output (10 runs):")
print(low_res.histogram(key='result'))

# run it with higher reps to get closer to a true 50/50 split
high_res = sim.run(rep_circuit, repetitions=1000)
print("\nHigh repetitions output (1000 runs):")
print(high_res.histogram(key='result'))