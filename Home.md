Stay Tuned! Coming soon\documentclass[22pt]{beamer}
\usetheme{warsaw}
\usepackage{graphicx} 
\usepackage{beamerthemesplit}
\usepackage{booktabs}
%\usepackage{listings}
%\usepackage[orientation=landscape,size=custom,width=42,height=21,scale=0.5,debug]{beamerposter} 
\usepackage[orientation=landscape, size=custom, width=36.07, height=20.32, scale=1.0]{beamerposter}
%\usepackage{enumitem}
\setbeamersize{text margin left=0.9em}  
\setbeamersize{text margin right=0.9em}
%\setbeamerfont{normal text}{size=\Large}
\title{\textbf{FortiGate Administrator training course Labs \\ }}
%\subtitle{(For Beginners)}
%\title{\huge{\textbf{Reset Linux Root Password using Grub }}}
\subtitle{\textbf{Setting Up Home Office Server(NAT,DNAT \& Firewall Policy)}}
\date{\begin{center}
		\includegraphics[width=0.75\linewidth]{FortiGate-Administration-labs/picture.png}
	\end{center}
 }
\begin{document}
	\begin{frame}[plain]
		\maketitle
	\end{frame}
 \begin{frame}{Welcome Back to Systechs!}
\textbf{Previous Video:} Configured FortiGate Network and System Settings.
\vspace{10pt}
\textbf{Today's Agenda:}
\begin{itemize}
    \item Demonstrate NAT, DNAT, and Firewall Policies
    \item Setting up a secure home office
    \item Enabling remote server access for employees
\end{itemize}
\end{frame}
\begin{frame}{Cyber Security Career}
\textbf{Interested in Cyber Security?}
\begin{itemize}
    \item Start your career by becoming an FCP.
    \item Join the FortiGate Administrator Training Labs on Udemy.
    \item Check the description for the enrollment link!
\end{itemize}
\end{frame}
\begin{frame}{Scenario Setup}
\textbf{Scenario:}
\begin{itemize}
    \item Small business home office setup with publicly accessible server.
    \item Secure remote worker access.
    \item Enable internet access for home office workers.
\end{itemize}
\textbf{Solution:} NAT, DNAT, and Firewall Policies.
\end{frame}
\begin{frame}{Network Topology}
\begin{itemize}
    \item NAT (WAN): 193.168.122.0/24
    \item LAN (Internal): 172.16.4.0/24
    \item External: 202.175.75.0/24
\end{itemize}
\vspace{0.30cm}
\textbf{IP configuration of Machines:} \\
\vspace{0.30cm}
\begin{table}[htbp]
    \centering
    \begin{tabular}{llcc}
        \toprule
        \textbf{Machine} & \textbf{Interface} & \textbf{IP Address} & \textbf{Default Gateway} \\
        \midrule
        \textbf{FortiGate Firewall} & WAN      & 193.168.122.2 & 193.168.122.1 \\
                           & LAN      & 172.16.4.3    & -             \\
                           & External & 202.175.75.2  & 202.175.75.1  \\
        \textbf{Internal VM }       & LAN       & 202.175.75.2  & 202.175.75.1  \\
        \textbf{External VM }& External & 202.175.75.2 & 202.175.75.1 \\
        \bottomrule
    \end{tabular}    
\end{table}

\end{frame}
\begin{frame}{What is NAT and DNAT?}
\textbf{NAT: Network Address Translation}
\begin{itemize}
    \item Translates private IPs to public IPs for outbound traffic.
    \item Used when internal devices access external networks.
\end{itemize}
\textbf{DNAT: Destination Network Address Translation}
\begin{itemize}
    \item Translates public IPs to private IPs for inbound traffic.
    \item Used when external users access internal resources.
\end{itemize}
\end{frame}
\begin{frame}{NAT versus DNAT}
\begin{itemize}
    \item \textbf{NAT:} Outbound traffic, translating private IPs to public IP.
    \item \textbf{DNAT:} Inbound traffic, translating public IP to private IP.
    \item NAT enables internet access.
    \item DNAT allows remote access to internal servers.
\end{itemize}
\end{frame}
\begin{frame}{What is a Firewall Policy?}
\begin{itemize}
    \item A set of rules controlling traffic flow between networks.
    \item Allows or denies traffic based on security requirements.
    \item Enforces security policies to protect internal networks.
\end{itemize}
\end{frame}
\begin{frame}{Lab Steps Overview}
\textbf{Steps to configure FortiGate Firewall:}
\begin{enumerate}
    \item Access FortiGate Firewall
    \item Configure Source NAT (SNAT)
    \item Configure Destination NAT (DNAT)
    \item Test the configuration
\end{enumerate}
\end{frame}
\begin{frame}{Step 1: Access FortiGate Firewall}
\begin{itemize}
    \item Open a web browser and navigate to the FortiGate management IP.
    \item Example: \texttt{https://172.16.4.2}
    \item Log in with admin credentials.
\end{itemize}
\end{frame}
\begin{frame}{Step 2: Configure Source NAT (SNAT)}
\begin{itemize}
    \item Go to \texttt{Policy \& Objects > Firewall Policy}.
    \item Create a new policy:
    \begin{itemize}
        \item Incoming Interface: LAN Port
        \item Outgoing Interface: WAN Port
        \item Source: LAN (193.168.1.0/24)
        \item Destination: All
        \item Schedule: Always
        \item Services: All
        \item Action: Accept
        \item Enable NAT and use the outgoing interface address.
    \end{itemize}
\end{itemize}
\end{frame}
\begin{frame}{Step 3: Configure Destination NAT (DNAT)}
\begin{itemize}
    \item Create another policy for DNAT:
    \begin{itemize}
        \item Incoming Interface: External Port
        \item Outgoing Interface: LAN Port 1
        \item Destination: LAN Port Address
        \item Schedule: Unchanged
        \item Service: HTTP (or All for demo purposes)
        \item Action: Accept
        \item Enable NAT and forward traffic to LAN Interface.
    \end{itemize}
\end{itemize}
\end{frame}
\begin{frame}{Step 4: Testing Configuration}
\begin{itemize}
    \item From internal (LAN) client, ping an external IP (e.g., 8.8.8.8).
    \item Note the ping result.
    \item From an external device, ping the server in your LAN.
    \item Check the amount of transmitted data and firewall logs.
\end{itemize}
\end{frame}

\begin{frame}{Summary}
\textbf{Key Points Covered:}
\begin{itemize}
    \item NAT translates IP addresses for secure communication.
    \item DNAT allows remote access to internal servers.
    \item Firewall Policies control traffic flow and enforce security.
    \item Together, they provide robust network security.
\end{itemize}
\end{frame}

\begin{frame}{Thank You!}
\begin{center}
\textbf{Thank you for watching!}

\vspace{10pt}
If you have any questions, feel free to ask in the comments.

\vspace{5pt}
Don't forget to subscribe to Systechs for more tutorials!
\end{center}
\end{frame}



 \end{document}