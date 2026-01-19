# Servo Motor Torque Calculations (X, Y and Z Axes)

## Given Data

Servo selected: SG90 Micro Servo  
Rated torque = 1.8 kg-cm  

1 kg-cm = 98.1 N-mm  

Available servo torque  
= 1.8 × 98.1  
= 176.6 N-mm  

Assumed servo horn radius (r) = 10 mm  
Acceleration due to gravity (g) ≈ 10 m/s²  
Coefficient of friction (μ) = 0.13  
Factor of Safety (F.O.S) = 1.5  

---

## X-Axis Calculations (Horizontal Motion)

Mass acting on X-axis = 120 g = 0.12 kg  

Weight force  
= m × g  
= 0.12 × 10  
= 1.2 N  

Friction force  
= μ × Weight  
= 0.13 × 1.2  
= 0.156 N  

Torque required  
= Force × radius  
= 0.156 × 10  
= 1.56 N-mm  

Torque including F.O.S  
= 1.56 × 1.5  
= 2.34 N-mm  

---

## Y-Axis Calculations (Vertical Swing)

Mass acting on Y-axis = 150 g = 0.15 kg  

Weight force  
= 0.15 × 10  
= 1.5 N  

Torque required  
= Weight × radius  
= 1.5 × 10  
= 15 N-mm  

Torque including F.O.S  
= 15 × 1.5  
= 22.5 N-mm  

---

## Z-Axis Calculations (Vertical Lifting)

Mass acting on Z-axis = 200 g = 0.20 kg  

Weight force  
= 0.20 × 10  
= 2.0 N  

Torque required  
= Weight × radius  
= 2.0 × 10  
= 20 N-mm  

Torque including F.O.S  
= 20 × 1.5  
= 30 N-mm  

---

## Final Comparison

Available servo torque = 176.6 N-mm  

X-axis required torque = 2.34 N-mm  
Y-axis required torque = 22.5 N-mm  
Z-axis required torque = 30 N-mm  

---

## Conclusion

The available torque of the SG90 micro servo motor is greater than the torque required for the X, Y, and Z axes even after applying a factor of safety.  

Therefore, the selected servo motor is suitable for operation along all three axes.
