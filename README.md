import { useState } from "react";

export default function RiskAssessmentTool() {
  const [formData, setFormData] = useState({
    teamSize: "",
    complexity: "",
    techStack: "",
    experience: "",
    dependencies: "",
    regulatory: "",
  });

  const [report, setReport] = useState("");

  const handleChange = (e) => {
    setFormData({ ...formData, [e.target.name]: e.target.value });
  };

  const calculateRisk = () => {
    let score = 0;

    // Simple scoring logic
    if (formData.complexity === "High") score += 30;
    if (formData.experience === "Low") score += 25;
    if (formData.dependencies === "Many") score += 20;
    if (formData.regulatory === "Strict") score += 25;

    if (Number(formData.teamSize) < 5) score += 15;

    let level = "Low Risk";
    if (score >= 30 && score < 60) level = "Medium Risk";
    if (score >= 60) level = "High Risk";

    setReport(`Risk Level: ${level} (Score: ${score})`);
  };

  return (
    <div className="flex justify-center items-center min-h-screen bg-gray-50">
      <div className="bg-white shadow-xl rounded-2xl p-8 w-full max-w-lg">
        <h1 className="text-2xl font-bold mb-6 text-center">
          IT Project Risk Assessment Tool
        </h1>

        {/* Inputs */}
        <input
          type="number"
          name="teamSize"
          placeholder="Team Size"
          value={formData.teamSize}
          onChange={handleChange}
          className="w-full p-3 border rounded-lg mb-4"
        />

        <select
          name="complexity"
          value={formData.complexity}
          onChange={handleChange}
          className="w-full p-3 border rounded-lg mb-4"
        >
          <option value="">Select Complexity</option>
          <option value="Low">Low</option>
          <option value="Medium">Medium</option>
          <option value="High">High</option>
        </select>

        <input
          type="text"
          name="techStack"
          placeholder="Technology Stack"
          value={formData.techStack}
          onChange={handleChange}
          className="w-full p-3 border rounded-lg mb-4"
        />

        <select
          name="experience"
          value={formData.experience}
          onChange={handleChange}
          className="w-full p-3 border rounded-lg mb-4"
        >
          <option value="">Select Experience Level</option>
          <option value="Low">Low</option>
          <option value="Medium">Medium</option>
          <option value="High">High</option>
        </select>

        <select
          name="dependencies"
          value={formData.dependencies}
          onChange={handleChange}
          className="w-full p-3 border rounded-lg mb-4"
        >
          <option value="">Select Dependencies</option>
          <option value="Few">Few</option>
          <option value="Some">Some</option>
          <option value="Many">Many</option>
        </select>

        <select
          name="regulatory"
          value={formData.regulatory}
          onChange={handleChange}
          className="w-full p-3 border rounded-lg mb-6"
        >
          <option value="">Select Regulatory Level</option>
          <option value="None">None</option>
          <option value="Moderate">Moderate</option>
          <option value="Strict">Strict</option>
        </select>

        <button
          onClick={calculateRisk}
          className="w-full bg-blue-600 hover:bg-blue-700 text-white font-bold py-3 rounded-lg transition"
        >
          Generate Risk Assessment Report
        </button>

        {report && (
          <div className="mt-6 p-4 bg-gray-100 border rounded-lg text-center font-semibold">
            {report}
          </div>
        )}
      </div>
    </div>
  );
}
