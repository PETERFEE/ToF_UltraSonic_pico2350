\documentclass[12pt, a4paper]{article}

\usepackage[utf8]{inputenc}
\usepackage{geometry}
\geometry{a4paper, margin=1in}
\usepackage{hyperref}
\usepackage{booktabs}
\usepackage{enumitem}
\usepackage{xcolor}

\title{\textbf{Pico Dual-Sensor Proximity Monitor}}
\author{}
\date{}

\begin{document}

\maketitle

\section*{Project Overview}
This project implements a dual-sensor distance monitoring system using a \textbf{Raspberry Pi Pico}. It simultaneously reads acoustic data from an Ultrasonic sensor and optical data from a VL53L1X Time-of-Flight (ToF) laser sensor. If an object breaches a defined threshold on either sensor, the system triggers a proximity warning.

A major feature of this repository is a \textbf{pure Raspberry Pi Pico C/C++ SDK port} of the Adafruit VL53L1X driver. All Arduino dependencies (\texttt{Wire.h}, \texttt{Arduino.h}, \texttt{delay()}) have been stripped out and replaced with native Pico hardware I2C and timing functions.

\section*{Features}
\begin{itemize}[label=\textbullet]
    \item \textbf{Dual-Sensor Fusion:} Combines acoustic (Ultrasonic) and optical (ToF) distance sensing for reliable obstacle detection.
    \item \textbf{Pure Pico SDK:} Built entirely using the official Raspberry Pi Pico C/C++ SDK. No Arduino core or wrappers required.
    \item \textbf{Custom VL53L1X Driver:} Includes a modified Adafruit VL53L1X library optimized for native Pico I2C (\texttt{i2c\_read\_blocking} / \texttt{i2c\_write\_blocking}).
    \item \textbf{Non-Blocking ToF Reads:} Utilizes the VL53L1X's \texttt{dataReady()} polling and interrupt clearing to prevent the MCU from locking up while waiting for laser pulses.
\end{itemize}

\section*{Hardware Requirements}
\begin{itemize}[label=\textbullet]
    \item Raspberry Pi Pico (RP2040 or RP2350)
    \item VL53L1X Time-of-Flight (ToF) Sensor Breakout
    \item HC-SR04 (or compatible) Ultrasonic Distance Sensor
    \item Jumper wires \& Breadboard
\end{itemize}

\section*{Pin Configuration}
\vspace{0.5cm}
\begin{center}
\begin{tabular}{@{}llcl@{}}
\toprule
\textbf{Component} & \textbf{Pin Name} & \textbf{Pico GPIO Pin} & \textbf{Notes} \\ \midrule
\textbf{Ultrasonic} & TRIG & \texttt{GP0} & Output \\
\textbf{Ultrasonic} & ECHO & \texttt{GP1} & Input \\
\textbf{VL53L1X} & XSHUT & \texttt{GP25} & Sensor Reset / Shutdown \\
\textbf{VL53L1X} & SDA & \texttt{GP28} & I2C0 SDA (Requires Pull-up) \\
\textbf{VL53L1X} & SCL & \texttt{GP29} & I2C0 SCL (Requires Pull-up) \\ \bottomrule
\end{tabular}
\end{center}
\vspace{0.5cm}

\noindent \textit{\textbf{Note:} Thresholds are currently configured to \textbf{15 cm} for the ultrasonic sensor and \textbf{150 mm} for the ToF sensor. These can be adjusted via macros in \texttt{DualSensor.cpp}.}

\section*{How It Works}
\begin{enumerate}
    \item \textbf{Hardware Initialization:} The system configures the GPIO pins for the ultrasonic trigger/echo and initializes \texttt{i2c0} at 400kHz for the ToF sensor.
    \item \textbf{Sensor Boot:} The VL53L1X is hard-reset via the \texttt{XSHUT} pin, configured with STMicroelectronics' recommended initialization registers, and commanded to start ranging.
    \item \textbf{Main Loop (100ms interval):}
    \begin{itemize}
        \item \textbf{Ultrasonic:} Fires a 10$\mu$s acoustic pulse and measures the echo return time to calculate distance in centimeters.
        \item \textbf{Time-of-Flight:} Polls the I2C status register. If a new laser measurement is ready, it fetches the distance in millimeters and clears the hardware interrupt to allow the next reading.
        \item \textbf{Logic:} Evaluates both readings. If either value is below the safety threshold, it outputs a \texttt{WARNING: TOO CLOSE!} message to the standard I/O via USB/UART.
    \end{itemize}
\end{enumerate}

\end{document}
