def validate_inputs(current, resistance):
    """Validate that inputs are positive numbers within acceptable engineering limits."""
    if not isinstance(current, (int, float)) or not isinstance(resistance, (int, float)):
        raise TypeError("Error: Current and resistance must be numeric values.")
    if current <= 0 or resistance <= 0:
        raise ValueError("Error: Current and resistance must be greater than zero (negative and zero values rejected).")
    if current > 1000 or resistance > 1_000_000:
        raise ValueError("Error: Input out of bounds (Max allowed: 1000 A for current, 1 MOhm for resistance).")


def calculate_voltage(current, resistance):
    """Calculate electrical voltage (V) in Volts using Ohm's Law: V = I * R."""
    return current * resistance


def calculate_power(voltage, current):
    """Calculate electrical power (P) in Watts: P = V * I."""
    return voltage * current


def analyze_circuit(current, resistance):
    """Main function to validate inputs and compute both voltage and power."""
    validate_inputs(current, resistance)
    voltage = calculate_voltage(current, resistance)
    power = calculate_power(voltage, current)
    return round(voltage, 2), round(power, 2)


if __name__ == "__main__":
    # Example 1: Current = 2.0 A, Resistance = 10.0 Ohms
    v1, p1 = analyze_circuit(current=2.0, resistance=10.0)
    print(f"Example 1 -> Voltage: {v1} V | Power: {p1} W")

    # Example 2: Current = 0.5 A, Resistance = 100.0 Ohms
    v2, p2 = analyze_circuit(current=0.5, resistance=100.0)
    print(f"Example 2 -> Voltage: {v2} V | Power: {p2} W")

    # Example 3: Testing negative, zero, and out-of-bounds inputs
    for bad_current, bad_res in [(-5.0, 10.0), (0.0, 10.0), (1500.0, 10.0)]:
        try:
            analyze_circuit(current=bad_current, resistance=bad_res)
        except ValueError as error:
            print(f"Invalid Input Test ({bad_current} A, {bad_res} Ohms) -> {error}")

"""
=== Saved Console Output ===
Example 1 -> Voltage: 20.0 V | Power: 40.0 W
Example 2 -> Voltage: 50.0 V | Power: 25.0 W
Invalid Input Test (-5.0 A, 10.0 Ohms) -> Error: Current and resistance must be greater than zero (negative and zero values rejected).
Invalid Input Test (0.0 A, 10.0 Ohms) -> Error: Current and resistance must be greater than zero (negative and zero values rejected).
Invalid Input Test (1500.0 A, 10.0 Ohms) -> Error: Input out of bounds (Max allowed: 1000 A for current, 1 MOhm for resistance).
"""
