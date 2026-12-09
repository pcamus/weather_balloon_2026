
# Flight data analysis.

>[!Note]
>Before performing the data analysis, the relative pressures expressed in the acquisition file were replaced with the absolute pressures as provided by the LPS22HB acquisition circuit (by multiplying them by the inverse of the coefficient used in the initial version of the program). The program `balloon2026_1_2.py` has also been corrected and no longer contains the correction coefficient. <br><br>Subsequently, the acquisition file `balloon_data.csv` was resampled from a 5-second acquisition period to 30 seconds in order to match the files provided by the amateur radio program.

The file with all data and graphics `balloon2026_data_final.xlsx` was created using by LibreOffice Calc and saved on xlsx format. 

>[!Warning]
>As my locale is French, the decimal separator is comma `,`.
>
The flight began at 2:13 PM local time (Brussels) and ended at 5:53 PM, for a total duration of 3 hours and 20 minutes.

## Equations of motion.
<table>
  <tr>
    <td width="30%">
      <img width="428" height="563" alt="up_fig" src="https://github.com/user-attachments/assets/52fd6122-1847-44b4-b27b-01beb1f55407" /> 
    </td>
    <td>
      <h3>Equation of motion for the balloon's ascent.</h3>
      <p></p>
      <p>Three forces are at play:      
        
- **Buoyancy** (Archimedes' force): $B = \rho_{\text{air}} \cdot V_{\text{balloon}} \cdot g$
- **Weight** (of the balloon and payload): $W = (m_{\text{balloon}} + m_{\text{payload}}) \cdot g$
- **Drag force**: $D = \frac{1}{2} \cdot C_x \cdot \rho_{\text{air}} \cdot S \cdot v^2$
  </p>
  <p>Due to Newton's second law: $m \cdot \vec{a} = m \cdot \frac{d \vec{v}}{dt} = \sum \vec{F}_i$
    and taking into account the signs of the forces and their same vertical directions, this leads to:</p>
    <p> 
    $$m \cdot \frac{dv}{dt} = \rho_{\text{air}} \cdot V_{\text{balloon}} \cdot g - m \cdot g - \frac{1}{2} \cdot C_x \cdot \rho_{\text{air}} \cdot S \cdot v^2 $$
    <p>$m = m_{\text{balloon}} + m_{\text{payload}}$</p>  
    </p>

  <p> $S$ is the cross section of the ballon, $v$ the ascent velocity and $C_x$ the aerodynamic coefficient</p>
  <p>Velocity is positive upwards.</p>  
 
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="30%">
      <img width="423" height="563" alt="down_fig" src="https://github.com/user-attachments/assets/0ef28b12-4326-4858-bbee-03b73f8cd3eb" /> 
    </td>
    <td>
      <h3>Equation of motion for the balloon's descent</h3>
      <p></p>
      <p>Three forces are at play:      
        
- **Weight** (of the balloon and payload): $W = (m_{\text{balloon}} + m_{\text{payload}}) \cdot g$
- **Drag force**: $D = \frac{1}{2} \cdot C_x \cdot \rho_{\text{air}} \cdot S \cdot v^2$
  </p>
  <p>Due to Newton's second law: $m \cdot \vec{a} = m \cdot \frac{d \vec{v}}{dt} = \sum \vec{F}_i$
    and taking into account the signs of the forces and their same vertical directions, this leads to:</p>
    <p>   
      $$m \cdot \frac{dv}{dt} = \frac{1}{2} \cdot C_x \cdot \rho_{\text{air}} \cdot S \cdot v^2 - m \cdot g$$
    </p>
     <p>$m = m_{\text{balloon}} + m_{\text{payload}}$</p> 
  </p>
  <p> $S$ is the cross section of the ballon, $v$ the ascent velocity and $C_x$ the aerodynamic coefficient</p>
  <p>Velocity is positive upwards.</p>
    </td>
  </tr>
</table>

## Measured altitude and vertical speed.

The data were extracted from the radio amateur flight files in [amateur.sondehub.org](https://amateur.sondehub.org/#!mt=Mapnik&mz=9&qm=31d&mc=51.2292,5.08887&f=ON7OT-11&q=ON7OT-11). 
<img width="1227" height="858" alt="alt and speed" src="https://github.com/user-attachments/assets/e70315b5-f629-47aa-8cfc-bc7ca630f93a" />


The average measured ascent velocity over the first 1,000 m is <b>4m/s</b>, and the descent velocity is <b>3.3 m/s</b>.Theoretical calculations for a 48-inch balloon with a 0.250 kg payload, an ascent Cx of 0.47([see here](https://www.mecaflux.com/en/ecoulements%20et%20trainee%20de%20sphere.htm)), a descent Cx of 0.75, and a parachute surface area of 0.79 m² give <b>4.8 m/s</b> for the ascent and <b>2.8 m/s</b> for the descent.

To perform the theoretical calculation, we assume terminal velocity by setting the acceleration term to zero ($\frac{dv}{dt} = 0$).

For the other parameters we take $\rho_{\text{air}}=1.292 kg/m^3$, g = $9.81m/s^2$, balloon diameter = $1.22 m$ and so $V_{\text{balloon}} = 0.905 m^3$, balloon mass (filled with hydrogen) = $0.326kg$, balloon cross section = $1.167m^2$.
<br>

## Temperature profile of atmosphere.

<img width="1000" height="600" alt="temperature_vs_altitude" src="https://github.com/user-attachments/assets/7b2dd72c-ee3f-4d6b-a545-e0b57037fb9b" />

Here is the temperature profile of the International Standard Atmosphere (ISA) between 0 and 40 km.

- 0 to 11 km (troposphere): the temperature decreases by about 6.5 °C per km, from 15 °C at ground level to −56.5 °C at the tropopause.
- 11 to 20 km: the temperature remains constant at −56.5 °C (isothermal layer, lower stratosphere).
- 20 to 32 km: it rises by about 1 °C per km.
- 32 to 40 km: the warming accelerates, at about 2.8 °C per km, reaching −22 °C at 40 km. This is due to the absorption of UV radiation by the ozone layer.

This is a conventional average profile. The actual temperature varies with latitude and season. 


## Measured inside & outside payload temperature vs altitude.

<img width="1272" height="849" alt="temp_up" src="https://github.com/user-attachments/assets/43995b71-691b-43db-8957-cc9ad6c17ea9" />

 If we take outside temperature difference from 5000m to 10000m in the upward trajectory we get : 28°C which results in a 5.6 °C variation per km
 The minimum temperature is -31°C at 14000 m.

<img width="1153" height="862" alt="temp_down" src="https://github.com/user-attachments/assets/d9f16cf7-08b0-4bcb-8496-fa9cd98d29bc" />

 If we take outside temperature difference from 10000 m to 3000 m in the downward trajectory we get : 44°C which results in a 6.3 °C variation per km.
 The minimum temperature is -47°C at 14500 m.

>[!Note]
>The differences between the theoretical curve and the measurements (the absence of isothermal plateau) are partly due to the temperature sensor heating up from solar radiation and therefore reading a higher temperature than the actual ambient air.<br><br>Another problem is the fact that the early temperature readings are skewed. While the reference temperature recorded at Uccle on September 27, 2026, at 2:00 PM was 22°C, the external sensor reported 31.5°C. This discrepancy occurred because the payload container was stored in a warm environment before launch; due to its high thermal inertia, the sensor failed to cool down to the ambient air temperature before lift-off.

If we look at the temperature curve inside the payload (red dotted line), its shape is closer to what is expected, with an offset relative to altitude due to the insulating effect of the expanded polystyrene housing.

<br>

## Pressure data and altitude estimate.

<img width="1249" height="828" alt="alt and pressure" src="https://github.com/user-attachments/assets/94ecbd2f-d160-43fd-aae0-e2d2f462b8f2" />


The blue curve represents the values measured by the lps22hb pressure sensor. The dashed curves correspond to 3 physical models of the relationship between pressure and altitude :

1. Thermodynamic formula (ideal gas law) using only the ground-level temperature.
2. Thermodynamic formula (ideal gas law) accounting for the temperature at each measurement point.
3. Barometric altitude (used in aviation).

Formula 1 & 2.<br>
$alt= alt_{ref}+29.271 \cdot T_{abs} \cdot ln({\frac{p_{ref}}{p}})$

Formula 3.<br>
$alt= alt_{ref}+153.846 \cdot T_{abs} \cdot {[1-{\frac{p}{p_{ref}}}]}^{0.190263}$

Références : 
- [Thermodynamic formula](https://en.wikipedia.org/wiki/Hypsometric_equation)
- [Barometric altitude formula](https://en.wikipedia.org/wiki/Barometric_formula)
- [Barometric formula and aviation](https://www.tarmacview.com/glossary/barometric-altitude/)

>[!Note]
>The absolute pressure at Uccle measured by our sensor is 1007.2 hPa, compared to 1003.6 hPa reported by the local weather station, representing a difference of 0.4%.
<br>

## Battery behavior.

<img width="1258" height="844" alt="battery" src="https://github.com/user-attachments/assets/85d097f4-ddbf-4736-8620-8b151fe9953a" />

The measured current is not plotted because it fluctuates very little (mean = 24.2 mA with a standard deviation of 0.8 mA).

We observe that when the battery remains at a temperature above 10°C, the discharge (modeled by the voltage) is linear. Afterwards, the battery appears to discharge more rapidly, following the temperature curve. However, when the temperature rises again, the battery "catches up" to the capacity expected from a linear discharge.
