
Our proposed solution is a mobile-first ambient AI scribe designed to leapfrog traditional HMIS adoption by seamlessly converting real-time doctor-patient conversations in Hinglish into structured, 
FHIR-compliant clinical notes. Key features include multilingual speech recognition, automatic speaker diarization to differentiate the doctor from the patient, and intelligent extraction 
of clinical entities (symptoms, diagnoses, and prescriptions). We are building this using a high-performance FastAPI backend that integrates open-source WhisperX for accurate transcription and audio 
separation, combined with an advanced LLM leveraging Pydantic structured outputs to map the extracted data strictly into standard FHIR JSON resources (Encounter, Condition, MedicationRequest). 
This end-to-end pipeline drastically reduces documentation time for medical staff while instantly generating interoperable, structured healthcare data.
The Github repo also containers the other approaches we tried.
