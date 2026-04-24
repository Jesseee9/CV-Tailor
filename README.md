# CV Tailor

## What It Does
CV Tailor is an AI-powered job application tool built on AWS PartyRock. It takes a CV and a job description as inputs and produces three outputs, a restructured CV tailored to the specific role, a cover letter connecting the candidate's real experience to the job requirements, and a gap analysis showing where the candidate is strong, partially matching, or missing what the employer is asking for.

## Why I Built It
I'm actively applying for IT roles and apprenticeships. Tailoring a CV and writing a cover letter for every application is time-consuming and repetitive. I built this tool to automate that process while keeping everything honest, it only works with what's already on the CV and never invents experience or skills.

## How It Works
The app uses three AI outputs powered by Claude on AWS PartyRock.

**Tailored CV** analyses the job description to identify what the employer prioritises, then reorders and reframes the CV so the most relevant experience appears first using the employer's own language.

**Cover Letter** writes a one-page letter connecting the candidate's actual experience directly to the job requirements. No generic statements, no filler.

**Gap Analysis** compares every requirement in the job description against the CV and identifies strong matches, partial matches, and gaps. For each gap it suggests an honest interview-ready response.

## Tools Used
AWS PartyRock, Claude (Anthropic)

## Live App
https://partyrock.aws/u/Jesse-9/tH-V-VpUz/CV-Tailor
