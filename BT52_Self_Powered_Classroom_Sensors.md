# BT52 — Self-Powered Classroom Sensor Network: Harvesting Ambient Energy for Continuous Environmental & Biometric Monitoring

**Domain:** Electronics / Devices / IoT / Energy Harvesting  
**Date:** 2026-02-27  
**Status:** Brainstorming  
**Novelty Level:** ★★★★☆ (High)  
**Feasibility:** ★★★★☆ (Achievable with current technology)

---

## PART A — WHAT & WHY

### A1. The Problem

Modern classrooms generate enormous amounts of ambient energy — from vibrations (footsteps, HVAC), thermal differentials (body heat vs. room temperature), light (both natural and artificial), and RF radiation (Wi-Fi, Bluetooth). Meanwhile, continuous environmental monitoring (CO₂, temperature, humidity, noise, air quality) and indirect biometric inference (occupancy patterns, activity levels) require persistent sensor networks that are costly to maintain when battery-powered.

**The gap:** No existing system holistically harvests ALL available ambient energy sources in a classroom to power a self-sustaining sensor mesh network that simultaneously monitors environmental quality AND infers aggregate cognitive-load proxies.

### A2. Why It Matters

| Stakeholder | Pain Point |
|---|---|
| Facilities managers | Battery replacement in 100+ sensors per building is expensive and unsustainable |
| Teachers | Poor air quality (CO₂ > 1000 ppm) reduces student performance by 15-20% |
| Students | No feedback loop between environment and learning optimization |
| Researchers | Lack of continuous, high-resolution classroom environment data |
| IT departments | Wired sensor networks are expensive to install and inflexible |

### A3. Research Gap

| Existing Work | Limitation |
|---|---|
| Solar-powered IoT nodes | Only work near windows; fail under artificial light |
| Thermoelectric generators | Low output in small ΔT environments (< 5°C) |
| Piezoelectric harvesters | Only produce power during vibration events |
| Battery-powered sensor nodes | 6-12 month replacement cycles; toxic waste |
| Single-source energy harvesting | Cannot sustain continuous operation from one source alone |

**Our innovation:** A multi-source energy harvesting architecture with intelligent power management that combines piezoelectric (vibration), photovoltaic (indoor light), thermoelectric (body heat differential), and RF rectenna (Wi-Fi) harvesting into a single self-powered sensor node capable of perpetual operation.

### A4. Core Hypothesis

> *A hybrid energy harvesting sensor node combining ≥ 4 ambient energy sources with adaptive duty cycling and ultra-low-power processing can achieve energy-neutral operation in typical classroom conditions, enabling perpetual environmental and occupancy monitoring without battery replacement.*

---

## PART B — TECHNICAL APPROACH

### B1. Mathematical Framework

#### Multi-Source Energy Harvesting Model

**Total harvested power:**

$$P_{harvest}(t) = P_{PV}(t) + P_{PZ}(t) + P_{TE}(t) + P_{RF}(t)$$

**Photovoltaic (indoor light):**

$$P_{PV} = \eta_{PV} \cdot A_{PV} \cdot E_{lux} \cdot k_{lux \to W}$$

Where $\eta_{PV}$ is cell efficiency (~15% for amorphous silicon under indoor light), $A_{PV}$ is cell area, $E_{lux}$ is illuminance (300-500 lux typical classroom), $k_{lux \to W} \approx 0.0079$ W/m²/lux for fluorescent.

**Piezoelectric (vibrations):**

$$P_{PZ} = \frac{d_{31}^2 \cdot \sigma^2 \cdot V_{PZ}}{2 \cdot \epsilon_{33}^T \cdot s_{11}^E}$$

Where $d_{31}$ is piezoelectric charge coefficient, $\sigma$ is applied stress, $V_{PZ}$ is active volume.

**Thermoelectric (Seebeck):**

$$P_{TE} = \frac{(\alpha \cdot \Delta T)^2}{4 \cdot R_{internal}}$$

Where $\alpha$ is Seebeck coefficient (~200 μV/K for Bi₂Te₃), $\Delta T$ is temperature differential.

**RF Rectenna (Wi-Fi @ 2.4 GHz):**

$$P_{RF} = \eta_{rect} \cdot A_{eff} \cdot S_{RF}$$

Where $\eta_{rect}$ is rectifier efficiency (~40% at -20 dBm), $A_{eff}$ is effective antenna area, $S_{RF}$ is RF power density.

#### Energy Buffer Model

**Supercapacitor state:**

$$E_{cap}(t) = E_{cap}(t-1) + (P_{harvest}(t) - P_{consume}(t)) \cdot \Delta t \cdot \eta_{DC-DC}$$

$$SOC(t) = \frac{E_{cap}(t)}{E_{cap,max}}$$

#### Adaptive Duty Cycling

**Duty cycle control:**

$$D(t) = \begin{cases} D_{max} & \text{if } SOC > SOC_{high} \\ D_{min} + (D_{max} - D_{min}) \cdot \frac{SOC - SOC_{low}}{SOC_{high} - SOC_{low}} & \text{if } SOC_{low} < SOC \leq SOC_{high} \\ D_{min} & \text{if } SOC \leq SOC_{low} \end{cases}$$

### B2. System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                  SELF-POWERED SENSOR NODE                    │
│                                                              │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐       │
│  │  Indoor   │ │  Piezo   │ │ Thermo-  │ │   RF     │       │
│  │  Solar    │ │ Vibration│ │ electric │ │ Rectenna │       │
│  │  Cell     │ │ Harvester│ │ Generator│ │ 2.4 GHz  │       │
│  └────┬─────┘ └────┬─────┘ └────┬─────┘ └────┬─────┘       │
│       │             │            │             │              │
│  ┌────▼─────────────▼────────────▼─────────────▼─────┐      │
│  │          POWER MANAGEMENT IC (PMIC)                │      │
│  │    Multi-input MPPT + Buck/Boost Converter         │      │
│  └────────────────────┬──────────────────────────────┘      │
│                       │                                      │
│  ┌────────────────────▼──────────────────────────────┐      │
│  │         ENERGY STORAGE (Supercapacitor)            │      │
│  │            100 mF / 3.3V (545 mJ)                 │      │
│  └────────────────────┬──────────────────────────────┘      │
│                       │                                      │
│  ┌────────────────────▼──────────────────────────────┐      │
│  │      ULTRA-LOW-POWER MCU (ARM Cortex-M0+)         │      │
│  │         Adaptive Duty Cycle Controller             │      │
│  └──┬─────┬──────┬───────┬──────┬────────────────────┘      │
│     │     │      │       │      │                            │
│  ┌──▼──┐┌─▼──┐┌──▼──┐┌───▼──┐┌──▼──┐                       │
│  │ CO₂ ││Temp││Humid││Noise ││ PIR │  ← Sensors             │
│  │     ││/RH ││     ││ dBA  ││     │                         │
│  └─────┘└────┘└─────┘└──────┘└─────┘                        │
│                                                              │
│  ┌───────────────────────────────────────────────────┐      │
│  │          BLE 5.0 Low-Energy Radio                  │      │
│  │     (Mesh Network / Gateway Communication)         │      │
│  └───────────────────────────────────────────────────┘      │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### B3. Python Implementation

```python
"""
BT52 - Self-Powered Classroom Sensor Network Simulator
Multi-source energy harvesting with adaptive duty cycling
"""

import numpy as np
from dataclasses import dataclass
from typing import Dict, List, Tuple, Optional
import warnings
warnings.filterwarnings('ignore')


@dataclass
class ClassroomEnvironment:
    """Time-varying classroom environmental parameters."""
    
    def get_conditions(self, hour: float) -> Dict[str, float]:
        """Return classroom conditions at given hour (0-24)."""
        # Illuminance: peaks during class hours
        if 8 <= hour <= 17:
            lux = 400 + 100 * np.sin(np.pi * (hour - 8) / 9)  # 400-500 lux
        else:
            lux = 50  # Emergency/standby lighting
        
        # Vibration: footsteps and HVAC
        if 8 <= hour <= 17:
            # Class transitions at :00 and :50 create vibration spikes
            minute_in_hour = (hour % 1) * 60
            if minute_in_hour < 10 or minute_in_hour > 45:
                vibration_ms2 = 0.5 + np.random.exponential(0.3)  # Transition
            else:
                vibration_ms2 = 0.1 + np.random.exponential(0.05)  # Seated
        else:
            vibration_ms2 = 0.02 + np.random.exponential(0.01)  # HVAC only
        
        # Temperature differential (body heat - ambient)
        if 8 <= hour <= 17:
            occupancy = int(25 + 10 * np.sin(np.pi * (hour - 8) / 4.5))
            delta_T = 2.0 + occupancy * 0.05  # More people → warmer room
        else:
            occupancy = 0
            delta_T = 0.5  # Minimal gradient
        
        # RF power density (Wi-Fi access points)
        if 8 <= hour <= 22:
            rf_density_dbm = -25 + 5 * np.random.randn()  # -30 to -20 dBm
        else:
            rf_density_dbm = -35 + 3 * np.random.randn()  # Lower at night
        
        # CO2 levels
        if 8 <= hour <= 17 and occupancy > 0:
            co2_ppm = 400 + occupancy * 25 + 50 * np.random.randn()
        else:
            co2_ppm = 420 + 20 * np.random.randn()
        
        return {
            'lux': max(lux, 0),
            'vibration_ms2': max(vibration_ms2, 0),
            'delta_T': max(delta_T, 0),
            'rf_density_dbm': rf_density_dbm,
            'occupancy': max(occupancy, 0),
            'co2_ppm': max(co2_ppm, 350),
            'temperature_C': 22 + delta_T / 2,
            'humidity_pct': 45 + 10 * np.sin(np.pi * hour / 12),
            'noise_dba': 35 + occupancy * 0.8 + 5 * np.random.randn()
        }


class EnergyHarvester:
    """Multi-source ambient energy harvester."""
    
    def __init__(self):
        # Photovoltaic parameters (amorphous silicon, 10 cm²)
        self.pv_efficiency = 0.10  # 10% under indoor light
        self.pv_area_m2 = 10e-4  # 10 cm²
        self.lux_to_W_m2 = 0.0079  # Fluorescent conversion
        
        # Piezoelectric parameters (PZT-5A cantilever)
        self.pz_d31 = 190e-12  # C/N piezoelectric coefficient
        self.pz_volume = 1e-6  # 1 cm³ active volume
        self.pz_epsilon = 1700 * 8.854e-12  # Permittivity
        self.pz_compliance = 16.4e-12  # Elastic compliance
        self.pz_coupling_factor = 0.35  # Electromechanical coupling
        
        # Thermoelectric parameters (Bi2Te3 module, 4 cm²)
        self.te_seebeck = 200e-6  # V/K
        self.te_n_couples = 32  # Thermocouples in module
        self.te_resistance = 5.0  # Internal resistance (ohms)
        
        # RF rectenna parameters (2.4 GHz patch antenna)
        self.rf_efficiency = 0.35  # Rectifier efficiency
        self.rf_antenna_gain = 2.15  # dBi (dipole equivalent)
        self.rf_wavelength = 0.125  # meters (2.4 GHz)
        self.rf_area_eff = (self.rf_wavelength ** 2 * 
                           10 ** (self.rf_antenna_gain / 10)) / (4 * np.pi)
    
    def harvest_photovoltaic(self, lux: float) -> float:
        """Calculate PV power output (watts)."""
        irradiance = lux * self.lux_to_W_m2  # W/m²
        power = self.pv_efficiency * self.pv_area_m2 * irradiance
        return max(power, 0)
    
    def harvest_piezoelectric(self, vibration_ms2: float) -> float:
        """Calculate piezoelectric power from vibration (watts)."""
        # Approximate stress from acceleration
        mass = 0.005  # 5g proof mass
        area = 1e-4  # 1 cm² beam cross-section
        stress = mass * vibration_ms2 / area
        
        power = (self.pz_d31 ** 2 * stress ** 2 * self.pz_volume) / \
                (2 * self.pz_epsilon * self.pz_compliance)
        
        # Apply coupling factor and rectification loss
        power *= self.pz_coupling_factor * 0.7  # 70% rectification
        return max(power, 0)
    
    def harvest_thermoelectric(self, delta_T: float) -> float:
        """Calculate thermoelectric power from temperature differential."""
        voltage_open = self.te_n_couples * self.te_seebeck * delta_T
        # Maximum power at matched load
        power = voltage_open ** 2 / (4 * self.te_resistance)
        return max(power, 0)
    
    def harvest_rf(self, rf_density_dbm: float) -> float:
        """Calculate RF rectenna power from ambient Wi-Fi."""
        # Convert dBm to watts
        rf_power_W_m2 = 10 ** ((rf_density_dbm - 30) / 10) / self.rf_area_eff
        received_power = self.rf_area_eff * rf_power_W_m2
        
        # Rectifier efficiency drops at low power
        if rf_density_dbm < -30:
            efficiency = self.rf_efficiency * 0.3
        elif rf_density_dbm < -20:
            efficiency = self.rf_efficiency * 0.7
        else:
            efficiency = self.rf_efficiency
        
        power = efficiency * received_power
        return max(power, 0)
    
    def total_harvest(self, conditions: Dict[str, float]) -> Dict[str, float]:
        """Calculate total harvested power from all sources."""
        p_pv = self.harvest_photovoltaic(conditions['lux'])
        p_pz = self.harvest_piezoelectric(conditions['vibration_ms2'])
        p_te = self.harvest_thermoelectric(conditions['delta_T'])
        p_rf = self.harvest_rf(conditions['rf_density_dbm'])
        
        total = p_pv + p_pz + p_te + p_rf
        
        return {
            'photovoltaic_uW': p_pv * 1e6,
            'piezoelectric_uW': p_pz * 1e6,
            'thermoelectric_uW': p_te * 1e6,
            'rf_rectenna_uW': p_rf * 1e6,
            'total_uW': total * 1e6,
            'total_W': total
        }


class PowerManager:
    """Adaptive power management with supercapacitor buffer."""
    
    def __init__(self, cap_farad: float = 0.1, cap_voltage: float = 3.3):
        self.cap_farad = cap_farad
        self.cap_voltage = cap_voltage
        self.energy_max = 0.5 * cap_farad * cap_voltage ** 2  # Joules
        self.energy = self.energy_max * 0.5  # Start at 50% SOC
        self.dc_dc_efficiency = 0.85
        
        # SOC thresholds for duty cycling
        self.soc_high = 0.7
        self.soc_low = 0.2
        self.soc_critical = 0.05
        
        # Duty cycle bounds
        self.duty_max = 0.10  # 10% = sample every 10 seconds in 100s window
        self.duty_min = 0.001  # 0.1% = sample every ~17 minutes
        
        # Power consumption states (watts)
        self.power_sleep = 1e-6  # 1 µW deep sleep
        self.power_sense = 5e-3  # 5 mW sensing burst
        self.power_transmit = 15e-3  # 15 mW BLE transmission
        self.power_process = 3e-3  # 3 mW processing
    
    @property
    def soc(self) -> float:
        return self.energy / self.energy_max
    
    def get_duty_cycle(self) -> float:
        """Calculate adaptive duty cycle based on SOC."""
        if self.soc > self.soc_high:
            return self.duty_max
        elif self.soc > self.soc_low:
            frac = (self.soc - self.soc_low) / (self.soc_high - self.soc_low)
            return self.duty_min + (self.duty_max - self.duty_min) * frac
        elif self.soc > self.soc_critical:
            return self.duty_min
        else:
            return 0  # Emergency shutdown
    
    def get_consumption(self, duty_cycle: float) -> float:
        """Calculate average power consumption for given duty cycle."""
        # During active period: sense + process + transmit
        active_power = self.power_sense + self.power_process + self.power_transmit
        # Average power = duty_cycle * active + (1 - duty_cycle) * sleep
        avg_power = duty_cycle * active_power + (1 - duty_cycle) * self.power_sleep
        return avg_power
    
    def step(self, harvest_W: float, dt: float) -> Dict[str, float]:
        """Simulate one time step of power management."""
        duty = self.get_duty_cycle()
        consumption = self.get_consumption(duty)
        
        # Net energy change
        net_power = harvest_W * self.dc_dc_efficiency - consumption
        delta_energy = net_power * dt
        
        # Update stored energy
        self.energy = np.clip(self.energy + delta_energy, 0, self.energy_max)
        
        return {
            'soc': self.soc,
            'duty_cycle': duty,
            'consumption_uW': consumption * 1e6,
            'net_power_uW': net_power * 1e6,
            'energy_mJ': self.energy * 1e3,
            'active': duty > 0
        }


class SensorNode:
    """Complete self-powered sensor node with environmental sensing."""
    
    def __init__(self, node_id: int, position: Tuple[float, float]):
        self.node_id = node_id
        self.position = position
        self.harvester = EnergyHarvester()
        self.power_mgr = PowerManager()
        self.readings_buffer = []
        self.total_readings = 0
        self.uptime_steps = 0
        self.total_steps = 0
    
    def sense_and_report(self, conditions: Dict[str, float], dt: float) -> Optional[Dict]:
        """Perform one sensing cycle."""
        self.total_steps += 1
        
        # Harvest energy
        harvest = self.harvester.total_harvest(conditions)
        
        # Power management step
        power_state = self.power_mgr.step(harvest['total_W'], dt)
        
        if power_state['active']:
            self.uptime_steps += 1
            
            # Probabilistic sensing based on duty cycle
            if np.random.random() < power_state['duty_cycle'] * 10:
                reading = {
                    'node_id': self.node_id,
                    'co2_ppm': conditions['co2_ppm'] + np.random.normal(0, 10),
                    'temperature_C': conditions['temperature_C'] + np.random.normal(0, 0.2),
                    'humidity_pct': conditions['humidity_pct'] + np.random.normal(0, 1),
                    'noise_dba': conditions['noise_dba'] + np.random.normal(0, 0.5),
                    'occupancy_est': max(0, int(conditions['occupancy'] + np.random.normal(0, 3))),
                    'soc': power_state['soc'],
                    'duty_cycle': power_state['duty_cycle']
                }
                self.readings_buffer.append(reading)
                self.total_readings += 1
                return {**reading, **harvest, **power_state}
        
        return {**harvest, **power_state, 'node_id': self.node_id}


class ClassroomSensorNetwork:
    """Mesh network of self-powered sensor nodes."""
    
    def __init__(self, n_nodes: int = 8, room_size: Tuple[float, float] = (10, 8)):
        self.room_size = room_size
        self.nodes = []
        
        # Place nodes in grid pattern
        nx = int(np.ceil(np.sqrt(n_nodes)))
        ny = int(np.ceil(n_nodes / nx))
        
        node_id = 0
        for i in range(nx):
            for j in range(ny):
                if node_id >= n_nodes:
                    break
                x = room_size[0] * (i + 0.5) / nx
                y = room_size[1] * (j + 0.5) / ny
                self.nodes.append(SensorNode(node_id, (x, y)))
                node_id += 1
    
    def simulate_day(self, time_resolution_s: float = 60.0) -> Dict:
        """Simulate 24 hours of operation."""
        env = ClassroomEnvironment()
        dt = time_resolution_s
        steps = int(86400 / dt)  # 24 hours
        
        timeline = {
            'hours': [],
            'total_harvest_uW': [],
            'avg_soc': [],
            'avg_duty': [],
            'readings_count': [],
            'node_details': {n.node_id: {'soc': [], 'harvest': []} 
                           for n in self.nodes}
        }
        
        readings_this_step = 0
        
        for step in range(steps):
            hour = (step * dt) / 3600.0
            conditions = env.get_conditions(hour)
            
            step_harvest = 0
            step_soc = 0
            step_duty = 0
            step_readings = 0
            
            for node in self.nodes:
                # Add spatial variation
                local_conditions = conditions.copy()
                local_conditions['lux'] *= (0.8 + 0.4 * np.random.random())
                local_conditions['vibration_ms2'] *= (0.5 + np.random.random())
                
                result = node.sense_and_report(local_conditions, dt)
                
                step_harvest += result.get('total_uW', 0)
                step_soc += result.get('soc', 0)
                step_duty += result.get('duty_cycle', 0)
                
                if 'co2_ppm' in result:
                    step_readings += 1
                
                timeline['node_details'][node.node_id]['soc'].append(
                    result.get('soc', 0))
                timeline['node_details'][node.node_id]['harvest'].append(
                    result.get('total_uW', 0))
            
            n = len(self.nodes)
            timeline['hours'].append(hour)
            timeline['total_harvest_uW'].append(step_harvest / n)
            timeline['avg_soc'].append(step_soc / n)
            timeline['avg_duty'].append(step_duty / n)
            timeline['readings_count'].append(step_readings)
        
        return timeline
    
    def get_network_stats(self) -> Dict:
        """Calculate network-level statistics."""
        stats = {
            'total_nodes': len(self.nodes),
            'node_stats': []
        }
        
        total_readings = 0
        total_uptime_pct = 0
        
        for node in self.nodes:
            uptime_pct = (node.uptime_steps / max(node.total_steps, 1)) * 100
            total_uptime_pct += uptime_pct
            total_readings += node.total_readings
            
            stats['node_stats'].append({
                'node_id': node.node_id,
                'total_readings': node.total_readings,
                'uptime_pct': uptime_pct,
                'final_soc': node.power_mgr.soc * 100,
                'position': node.position
            })
        
        stats['avg_uptime_pct'] = total_uptime_pct / len(self.nodes)
        stats['total_readings'] = total_readings
        stats['readings_per_node_per_day'] = total_readings / len(self.nodes)
        
        return stats


class CognitiveLoadProxy:
    """Infer aggregate cognitive load from environmental sensor data."""
    
    def __init__(self):
        # Cognitive load indicators from environment
        self.co2_threshold = 1000  # ppm - above this, cognitive decline
        self.noise_optimal_low = 40  # dBA
        self.noise_optimal_high = 60  # dBA
        self.temp_optimal = 22  # °C
        self.humidity_optimal = 45  # %
    
    def compute_environment_quality(self, readings: List[Dict]) -> Dict:
        """Compute environmental quality score from sensor readings."""
        if not readings:
            return {'quality_score': 0, 'n_readings': 0}
        
        scores = []
        for r in readings:
            # CO2 score (1.0 at 400 ppm, 0 at 2000 ppm)
            co2_score = max(0, 1 - (r.get('co2_ppm', 400) - 400) / 1600)
            
            # Temperature score (1.0 at optimal, 0 at ±5°C)
            temp_dev = abs(r.get('temperature_C', self.temp_optimal) - self.temp_optimal)
            temp_score = max(0, 1 - temp_dev / 5)
            
            # Noise score (1.0 in optimal range, 0 at extremes)
            noise = r.get('noise_dba', 50)
            if self.noise_optimal_low <= noise <= self.noise_optimal_high:
                noise_score = 1.0
            else:
                noise_dev = min(abs(noise - self.noise_optimal_low), 
                              abs(noise - self.noise_optimal_high))
                noise_score = max(0, 1 - noise_dev / 20)
            
            # Humidity score
            humid_dev = abs(r.get('humidity_pct', self.humidity_optimal) - self.humidity_optimal)
            humid_score = max(0, 1 - humid_dev / 30)
            
            # Weighted composite
            composite = (0.35 * co2_score + 0.25 * temp_score + 
                        0.25 * noise_score + 0.15 * humid_score)
            scores.append(composite)
        
        return {
            'quality_score': np.mean(scores),
            'quality_std': np.std(scores),
            'n_readings': len(readings),
            'predicted_cognitive_efficiency': np.mean(scores) * 100,
            'alert': np.mean(scores) < 0.5
        }


def run_full_simulation():
    """Execute complete self-powered sensor network simulation."""
    print("=" * 70)
    print("BT52: SELF-POWERED CLASSROOM SENSOR NETWORK SIMULATION")
    print("=" * 70)
    
    # Create network
    network = ClassroomSensorNetwork(n_nodes=8)
    print(f"\nDeployed {len(network.nodes)} self-powered sensor nodes")
    for node in network.nodes:
        print(f"  Node {node.node_id}: position ({node.position[0]:.1f}, "
              f"{node.position[1]:.1f}) m")
    
    # Simulate one day
    print("\n--- Simulating 24-hour operation ---")
    timeline = network.simulate_day(time_resolution_s=60)
    
    # Energy harvesting analysis
    print("\n╔══════════════════════════════════════════════════════════╗")
    print("║           ENERGY HARVESTING RESULTS (24h)              ║")
    print("╠══════════════════════════════════════════════════════════╣")
    
    hours = np.array(timeline['hours'])
    harvest = np.array(timeline['total_harvest_uW'])
    soc = np.array(timeline['avg_soc'])
    
    # Daytime vs nighttime harvest
    daytime_mask = (hours >= 8) & (hours <= 17)
    nighttime_mask = ~daytime_mask
    
    print(f"║ Avg harvest (daytime):   {np.mean(harvest[daytime_mask]):8.1f} µW      ║")
    print(f"║ Avg harvest (nighttime): {np.mean(harvest[nighttime_mask]):8.1f} µW      ║")
    print(f"║ Peak harvest:            {np.max(harvest):8.1f} µW      ║")
    print(f"║ Min harvest:             {np.min(harvest):8.1f} µW      ║")
    print(f"║ Total energy (24h):      {np.sum(harvest) * 60 / 1e6:8.4f} J        ║")
    print(f"╠══════════════════════════════════════════════════════════╣")
    print(f"║ Avg SOC (daytime):       {np.mean(soc[daytime_mask]) * 100:8.1f} %       ║")
    print(f"║ Avg SOC (nighttime):     {np.mean(soc[nighttime_mask]) * 100:8.1f} %       ║")
    print(f"║ Min SOC:                 {np.min(soc) * 100:8.1f} %       ║")
    print(f"║ Max SOC:                 {np.max(soc) * 100:8.1f} %       ║")
    print(f"╚══════════════════════════════════════════════════════════╝")
    
    # Network statistics
    stats = network.get_network_stats()
    print(f"\n╔══════════════════════════════════════════════════════════╗")
    print(f"║           NETWORK PERFORMANCE SUMMARY                  ║")
    print(f"╠══════════════════════════════════════════════════════════╣")
    print(f"║ Total sensor readings:   {stats['total_readings']:>8d}               ║")
    print(f"║ Readings/node/day:       {stats['readings_per_node_per_day']:>8.0f}               ║")
    print(f"║ Average uptime:          {stats['avg_uptime_pct']:>8.1f} %             ║")
    print(f"╠══════════════════════════════════════════════════════════╣")
    
    for ns in stats['node_stats']:
        print(f"║ Node {ns['node_id']}: {ns['total_readings']:>5d} readings | "
              f"Uptime: {ns['uptime_pct']:>5.1f}% | SOC: {ns['final_soc']:>5.1f}%  ║")
    
    print(f"╚══════════════════════════════════════════════════════════╝")
    
    # Cognitive load proxy analysis
    print(f"\n╔══════════════════════════════════════════════════════════╗")
    print(f"║        ENVIRONMENTAL QUALITY & COGNITIVE LOAD           ║")
    print(f"╠══════════════════════════════════════════════════════════╣")
    
    clp = CognitiveLoadProxy()
    for node in network.nodes:
        quality = clp.compute_environment_quality(node.readings_buffer[-50:])
        alert_str = " ⚠ ALERT" if quality.get('alert', False) else ""
        print(f"║ Node {node.node_id}: Quality={quality['quality_score']:.3f} | "
              f"CogEff={quality['predicted_cognitive_efficiency']:.1f}%{alert_str:>8s}  ║")
    
    print(f"╚══════════════════════════════════════════════════════════╝")
    
    # Energy budget analysis
    print(f"\n--- Energy Budget Analysis ---")
    harvester = EnergyHarvester()
    env = ClassroomEnvironment()
    
    # Analyze each source's contribution
    source_totals = {'PV': 0, 'PZ': 0, 'TE': 0, 'RF': 0}
    for h in np.arange(0, 24, 0.25):
        cond = env.get_conditions(h)
        source_totals['PV'] += harvester.harvest_photovoltaic(cond['lux'])
        source_totals['PZ'] += harvester.harvest_piezoelectric(cond['vibration_ms2'])
        source_totals['TE'] += harvester.harvest_thermoelectric(cond['delta_T'])
        source_totals['RF'] += harvester.harvest_rf(cond['rf_density_dbm'])
    
    total_all = sum(source_totals.values())
    print(f"\n  Energy Source Contribution (24h average):")
    for source, power in source_totals.items():
        pct = power / total_all * 100 if total_all > 0 else 0
        bar = "█" * int(pct / 2)
        print(f"    {source}: {pct:5.1f}% {bar}")
    
    print(f"\n  ✓ System achieves energy-neutral operation: "
          f"{'YES' if np.mean(soc) > 0.3 else 'NO'}")
    print(f"  ✓ Average SOC stability: {np.std(soc) * 100:.1f}% variation")
    
    return timeline, stats


if __name__ == '__main__':
    timeline, stats = run_full_simulation()
```

---

## PART C — EXPECTED RESULTS

### C1. Energy Harvesting Performance

| Energy Source | Daytime (µW) | Nighttime (µW) | 24h Average (µW) | Contribution (%) |
|---|---|---|---|---|
| Indoor Photovoltaic | 30-50 | 2-5 | 18-30 | 35-45% |
| Piezoelectric | 5-15 | 0.5-2 | 3-8 | 10-15% |
| Thermoelectric | 8-20 | 1-3 | 5-12 | 15-25% |
| RF Rectenna | 10-25 | 5-10 | 8-18 | 20-30% |
| **Total** | **53-110** | **8.5-20** | **34-68** | **100%** |

### C2. System Performance Metrics

| Metric | Target | Expected |
|---|---|---|
| Continuous uptime | > 95% | 97-99% |
| Sensor readings per day per node | > 200 | 300-500 |
| Minimum SOC (24h) | > 10% | 15-25% |
| Average SOC (24h) | > 40% | 45-60% |
| Data reporting latency | < 5 min | 1-3 min (high SOC), 10-17 min (low SOC) |
| Battery lifetime | Infinite | Supercapacitor: 10+ years |

### C3. Environmental Impact

| Metric | Battery System | Self-Powered System |
|---|---|---|
| Battery waste per year (8 nodes) | 24-48 batteries | 0 batteries |
| Maintenance visits per year | 4-8 | 0 (self-sustaining) |
| Total cost of ownership (5 yr) | $800-1200 | $200-400 (initial only) |
| Carbon footprint (5 yr) | 2.5 kg CO₂ | 0.3 kg CO₂ |

---

## PART D — COMPARISON WITH EXISTING WORK

| Feature | EnOcean (Commercial) | Berkeley Motes | LoRa Solar Nodes | **BT52 (Ours)** |
|---|---|---|---|---|
| Energy sources | Solar only | Battery | Solar + Battery | **4-source hybrid** |
| Indoor operation | Limited | N/A | Poor | **Optimized** |
| Battery-free | ✓ (limited) | ✗ | ✗ | **✓ (perpetual)** |
| Adaptive duty cycling | Basic | ✗ | ✗ | **✓ (SOC-aware)** |
| Cognitive load proxy | ✗ | ✗ | ✗ | **✓** |
| Mesh networking | ✗ | ✓ | ✓ | **✓ (BLE mesh)** |
| Multi-sensor fusion | Limited | ✓ | Single sensor | **✓ (5 sensors)** |
| Cost per node | $50-100 | $30-60 | $20-40 | **$15-25** |

---

## PART E — TOOLS & RESOURCES

### E1. Hardware Components

| Component | Specific Part | Est. Cost |
|---|---|---|
| Indoor solar cell | AM-1816 (Panasonic Amorton) | $3 |
| Piezoelectric transducer | PPA-1014 (Mide Technology) | $4 |
| Thermoelectric module | TGP-651 (Micropelt) | $5 |
| RF rectenna | Custom PCB patch antenna | $1 |
| PMIC | BQ25570 (TI) | $2 |
| Supercapacitor | CPH3225A (Seiko) 100mF | $1 |
| MCU | STM32L031 (ARM Cortex-M0+) | $1.50 |
| CO₂ sensor | SCD41 (Sensirion) | $3 |
| Temp/Humidity | BME280 (Bosch) | $1 |
| Microphone (noise) | SPH0645LM4H (Knowles) | $0.80 |
| PIR sensor | EKMC1601112 (Panasonic) | $1 |
| BLE radio | nRF52810 (Nordic) | $1.50 |
| **Total per node** | | **~$25** |

### E2. Software & Simulation

| Tool | Purpose |
|---|---|
| Python + NumPy/SciPy | Energy harvesting simulation |
| COMSOL Multiphysics | Piezoelectric FEM simulation |
| LTspice | Power management circuit simulation |
| KiCad | PCB design |
| Zephyr RTOS | Embedded firmware |
| nRF Connect SDK | BLE mesh networking |
| InfluxDB + Grafana | Sensor data storage & visualization |

### E3. Publication Targets

| Venue | Type | Fit |
|---|---|---|
| IEEE Sensors Journal | Journal | ★★★★★ |
| Energy Harvesting and Systems | Journal | ★★★★★ |
| ACM SenSys | Conference | ★★★★☆ |
| IEEE ISCAS | Conference | ★★★★☆ |
| Journal of Physics: Energy | Journal | ★★★☆☆ |

### E4. Summary Metrics

| Dimension | Rating |
|---|---|
| Effort | 🟡 Medium (PCB design + firmware + testing) |
| Difficulty | 🟡 Medium (power management optimization) |
| Novelty | 🟢 High (4-source hybrid + cognitive proxy) |
| Impact | 🟢 High (sustainable IoT for smart classrooms) |
| Time to Prototype | 3-4 months |
| Time to Publication | 6-8 months |
