# Threat Model Stencil System

This document provides detailed technical documentation of the Microsoft Security Threat Model Stencil System, the core framework that enables comprehensive multi-cloud threat modeling through reusable stencils and standardized threat properties. The system provides predefined components for Azure, AWS, and SaaS environments, along with compliance-based threat properties supporting 27+ security standards.

For information about template file formats and binary implementations, see Template Files and Versions. For practical usage examples and sample implementations, see Sample Implementations.

## Core System Architecture

The Threat Model Stencil System operates as a hierarchical component library that provides standardized building blocks for threat modeling across multiple cloud environments. The system consists of two primary subsystems: the Stencil Library and the Threat Properties Framework.

### System Component Overview

<img width="1641" height="381" alt="image" src="https://github.com/user-attachments/assets/cb3c9fb1-d43e-4382-a465-90160af53ce3" />

## Stencil Categories and Components
The stencil system organizes components into six primary categories, each containing specific implementations for different cloud environments and architectural patterns.

### Azure Asset Stencils
Azure Asset stencils represent core Azure infrastructure and identity components: