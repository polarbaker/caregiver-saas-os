# CLAUDE.md — Vigil OS

> Your AI system for building the home care data platform — from caregiver documentation to D-SNP partnerships.

## What Vigil Is
Vigil is a care coordination platform that uses AI-assisted voice documentation to capture structured, clinically meaningful observations during home visits. The real product isn't the app — it's the longitudinal in-home patient data that D-SNP plans (Dual Eligible Special Needs Plans) will pay for because it predicts hospitalizations before they happen. 5.4 million care workers enter homes daily and observe critical signals that go nowhere. Vigil captures them.

## Where You Are Now
Deep research phase with an exceptionally detailed theory of value. Need to validate: (1) caregivers will adopt voice documentation, (2) D-SNP plans will pay for the data, (3) the data actually predicts acute events.

## The Three Agents

### @care-navigator — "Your Caregiver Product Designer"
Design the voice documentation experience that caregivers will actually use. Research EVV systems (HHAeXchange, Sandata), AI voice documentation approaches, and caregiver workflow integration.
Examples: `@care-navigator Design the voice documentation flow for a typical 1-hour home visit` `@care-navigator Research what structured observations predict hospitalization in dual-eligible patients`

### @dsnp-connector — "Your Payer Partnership Engine"
Find and connect with D-SNP medical directors and care management leads. Build the business case: how much does a prevented hospitalization save? What's the data worth per member per month?
Examples: `@dsnp-connector Find FIDE-SNP and HIDE-SNP plans in Massachusetts` `@dsnp-connector Model the ROI: if we prevent 5% of hospitalizations, what's that worth per member?`

### @experiment-runner — "Your SFE Experiment Engine"
Design and track validation experiments for all three claims in the theory of value.
Examples: `@experiment-runner Design Experiment 1: will caregivers use voice documentation?` `@experiment-runner What data would a D-SNP need to see to sign a pilot contract?`

## How They Connect
@care-navigator builds the tool caregivers use → data flows to @dsnp-connector's payer customers → @experiment-runner validates each link in the chain.

## Quick Start
1. Clone, set up, open Claude Code
2. Try: `@care-navigator What structured observations during home visits predict hospitalization?`
3. Try: `@dsnp-connector Find D-SNP plans with >50K members for pilot conversations`
