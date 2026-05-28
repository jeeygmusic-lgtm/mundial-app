import { useState, useEffect, useRef } from "react";

const MATCHES = [
  { id: 1, date: "2026-06-11", time: "13:00", group: "A", home: "México", away: "Sudáfrica", stadium: "Ciudad de México", phase: "Grupo" },
  { id: 2, date: "2026-06-11", time: "20:00", group: "A", home: "Corea del Sur", away: "Chequia", stadium: "Guadalajara", phase: "Grupo" },
  { id: 3, date: "2026-06-12", time: "13:00", group: "B", home: "Canadá", away: "Bosnia y Herzegovina", stadium: "Toronto", phase: "Grupo" },
  { id: 4, date: "2026-06-12", time: "19:00", group: "D", home: "Estados Unidos", away: "Paraguay", stadium: "Los Angeles", phase: "Grupo" },
  { id: 5, date: "2026-06-13", time: "13:00", group: "B", home: "Qatar", away: "Suiza", stadium: "San Francisco", phase: "Grupo" },
  { id: 6, date: "2026-06-13", time: "16:00", group: "C", home: "Brasil", away: "Marruecos", stadium: "Nueva York/Nueva Jersey", phase: "Grupo" },
  { id: 7, date: "2026-06-13", time: "19:00", group: "C", home: "Haití", away: "Escocia", stadium: "Nueva York/Nueva Jersey", phase: "Grupo" },
  { id: 8, date: "2026-06-13", time: "22:00", group: "D", home: "Australia", away: "Turquía", stadium: "Vancouver", phase: "Grupo" },
  { id: 9, date: "2026-06-14", time: "11:00", group: "E", home: "Alemania", away: "Curazao", stadium: "Houston", phase: "Grupo" },
  { id: 10, date: "2026-06-14", time: "14:00", group: "F", home: "Países Bajos", away: "Japón", stadium: "Dallas", phase: "Grupo" },
  { id: 11, date: "2026-06-14", time: "17:00", group: "E", home: "Costa de Marfil", away: "Ecuador", stadium: "Filadelfia", phase: "Grupo" },
  { id: 12, date: "2026-06-14", time: "20:00", group: "F", home: "Suecia", away: "Túnez", stadium: "Monterrey", phase: "Grupo" },
  { id: 13, date: "2026-06-15", time: "10:00", group: "H", home: "España", away: "Cabo Verde", stadium: "Atlanta", phase: "Grupo" },
  { id: 14, date: "2026-06-15", time: "13:00", group: "G", home: "Bélgica", away: "Egipto", stadium: "Seattle", phase: "Grupo" },
  { id: 15, date: "2026-06-15", time: "16:00", group: "H", home: "Arabia Saudita", away: "Uruguay", stadium: "Miami", phase: "Grupo" },
  { id: 16, date: "2026-06-15", time: "19:00", group: "G", home: "Irán", away: "Nueva Zelanda", stadium: "Los Angeles", phase: "Grupo" },
  { id: 17, date: "2026-06-16", time: "13:00", group: "I", home: "Francia", away: "Senegal", stadium: "Nueva York/Nueva Jersey", phase: "Grupo" },
  { id: 18, date: "2026-06-16", time: "16:00", group: "I", home: "Irak", away: "Noruega", stadium: "Boston", phase: "Grupo" },
  { id: 19, date: "2026-06-16", time: "19:00", group: "J", home: "Argentina", away: "Argelia", stadium: "Kansas City", phase: "Grupo" },
  { id: 20, date: "2026-06-16", time: "22:00", group: "J", home: "Austria", away: "Jordania", stadium: "San Francisco", phase: "Grupo" },
  { id: 21, date: "2026-06-17", time: "11:00", group: "K", home: "Portugal", away: "RD Congo", stadium: "Houston", phase: "Grupo" },
  { id: 22, date: "2026-06-17", time: "14:00", group: "L", home: "Inglaterra", away: "Croacia", stadium: "Dallas", phase: "Grupo" },
  { id: 23, date: "2026-06-17", time: "17:00", group: "L", home: "Ghana", away: "Panamá", stadium: "Toronto", phase: "Grupo" },
  { id: 24, date: "2026-06-17", time: "20:00", group: "K", home: "Uzbekistán", away: "Colombia", stadium: "Ciudad de México", phase: "Grupo" },
  { id: 25, date: "2026-06-18", time: "10:00", group: "A", home: "Chequia", away: "Sudáfrica", stadium: "Atlanta", phase: "Grupo" },
  { id: 26, date: "2026-06-18", time: "13:00", group: "B", home: "Suiza", away: "Bosnia y Herzegovina", stadium: "Los Angeles", phase: "Grupo" },
  { id: 27, date: "2026-06-18", time: "16:00", group: "B", home: "Canadá", away: "Qatar", stadium: "Vancouver", phase: "Grupo" },
  { id: 28, date: "2026-06-18", time: "19:00", group: "A", home: "México", away: "Corea del Sur", stadium: "Guadalajara", phase: "Grupo" },
  { id: 29, date: "2026-06-19", time: "13:00", group: "D", home: "Estados Unidos", away: "Australia", stadium: "Seattle", phase: "Grupo" },
  { id: 30, date: "2026-06-19", time: "16:00", group: "C", home: "Escocia", away: "Marruecos", stadium: "Boston", phase: "Grupo" },
  { id: 31, date: "2026-06-19", time: "19:00", group: "C", home: "Brasil", away: "Haití", stadium: "Filadelfia", phase: "Grupo" },
  { id: 32, date: "2026-06-19", time: "22:00", group: "D", home: "Turquía", away: "Paraguay", stadium: "San Francisco", phase: "Grupo" },
  { id: 33, date: "2026-06-20", time: "11:00", group: "F", home: "Países Bajos", away: "Suecia", stadium: "Houston", phase: "Grupo" },
  { id: 34, date: "2026-06-20", time: "14:00", group: "E", home: "Alemania", away: "Costa de Marfil", stadium: "Toronto", phase: "Grupo" },
  { id: 35, date: "2026-06-20", time: "18:00", group: "E", home: "Ecuador", away: "Curazao", stadium: "Kansas City", phase: "Grupo" },
  { id: 36, date: "2026-06-20", time: "22:00", group: "F", home: "Túnez", away: "Japón", stadium: "Monterrey", phase: "Grupo" },
  { id: 37, date: "2026-06-21", time: "10:00", group: "H", home: "España", away: "Arabia Saudita", stadium: "Atlanta", phase: "Grupo" },
  { id: 38, date: "2026-06-21", time: "13:00", group: "G", home: "Bélgica", away: "Irán", stadium: "Los Angeles", phase: "Grupo" },
  { id: 39, date: "2026-06-21", time: "16:00", group: "H", home: "Uruguay", away: "Cabo Verde", stadium: "Miami", phase: "Grupo" },
  { id: 40, date: "2026-06-21", time: "19:00", group: "G", home: "Nueva Zelanda", away: "Egipto", stadium: "Vancouver", phase: "Grupo" },
  { id: 41, date: "2026-06-22", time: "11:00", group: "J", home: "Argentina", away: "Austria", stadium: "Dallas", phase: "Grupo" },
  { id: 42, date: "2026-06-22", time: "15:00", group: "I", home: "Francia", away: "Irak", stadium: "Filadelfia", phase: "Grupo" },
  { id: 43, date: "2026-06-22", time: "18:00", group: "I", home: "Noruega", away: "Senegal", stadium: "Nueva York/Nueva Jersey", phase: "Grupo" },
  { id: 44, date: "2026-06-22", time: "21:00", group: "J", home: "Jordania", away: "Argelia", stadium: "San Francisco", phase: "Grupo" },
  { id: 45, date: "2026-06-23", time: "11:00", group: "K", home: "Portugal", away: "Uzbekistán", stadium: "Houston", phase: "Grupo" },
  { id: 46, date: "2026-06-23", time: "14:00", group: "L", home: "Inglaterra", away: "Ghana", stadium: "Boston", phase: "Grupo" },
  { id: 47, date: "2026-06-23", time: "17:00", group: "L", home: "Panamá", away: "Croacia", stadium: "Toronto", phase: "Grupo" },
  { id: 48, date: "2026-06-23", time: "20:00", group: "K", home: "Colombia", away: "RD Congo", stadium: "Guadalajara", phase: "Grupo" },
  { id: 49, date: "2026-06-24", time: "13:00", group: "B", home: "Suiza", away: "Canadá", stadium: "Vancouver", phase: "Grupo" },
  { id: 50, date: "2026-06-24", time: "13:00", group: "B", home: "Bosnia y Herzegovina", away: "Qatar", stadium: "Seattle", phase: "Grupo" },
  { id: 51, date: "2026-06-24", time: "16:00", group: "C", home: "Escocia", away: "Brasil", stadium: "Miami", phase: "Grupo" },
  { id: 52, date: "2026-06-24", time: "16:00", group: "C", home: "Marruecos", away: "Haití", stadium: "Atlanta", phase: "Grupo" },
  { id: 53, date: "2026-06-24", time: "19:00", group: "A", home: "Chequia", away: "México", stadium: "Ciudad de México", phase: "Grupo" },
  { id: 54, date: "2026-06-24", time: "19:00", group: "A", home: "Sudáfrica", away: "Corea del Sur", stadium: "Monterrey", phase: "Grupo" },
  { id: 55, date: "2026-06-25", time: "14:00", group: "E", home: "Curazao", away: "Costa de Marfil", stadium: "Filadelfia", phase: "Grupo" },
  { id: 56, date: "2026-06-25", time: "14:00", group: "E", home: "Ecuador", away: "Alemania", stadium: "Nueva York/Nueva Jersey", phase: "Grupo" },
  { id: 57, date: "2026-06-25", time: "17:00", group: "F", home: "Japón", away: "Suecia", stadium: "Dallas", phase: "Grupo" },
  { id: 58, date: "2026-06-25", time: "17:00", group: "F", home: "Túnez", away: "Países Bajos", stadium: "Kansas City", phase: "Grupo" },
  { id: 59, date: "2026-06-25", time: "20:00", group: "D", home: "Turquía", away: "Estados Unidos", stadium: "Los Angeles", phase: "Grupo" },
  { id: 60, date: "2026-06-25", time: "20:00", group: "D", home: "Paraguay", away: "Australia", stadium: "San Francisco", phase: "Grupo" },
  { id: 61, date: "2026-06-26", time: "13:00", group: "I", home: "Noruega", away: "Francia", stadium: "Boston", phase: "Grupo" },
  { id: 62, date: "2026-06-26", time: "13:00", group: "I", home: "Senegal", away: "Irak", stadium: "Toronto", phase: "Grupo" },
  { id: 63, date: "2026-06-26", time: "18:00", group: "H", home: "Cabo Verde", away: "Arabia Saudita", stadium: "Houston", phase: "Grupo" },
  { id: 64, date: "2026-06-26", time: "18:00", group: "H", home: "Uruguay", away: "España", stadium: "Guadalajara", phase: "Grupo" },
  { id: 65, date: "2026-06-26", time: "21:00", group: "G", home: "Egipto", away: "Irán", stadium: "Seattle", phase: "Grupo" },
  { id: 66, date: "2026-06-26", time: "21:00", group: "G", home: "Nueva Zelanda", away: "Bélgica", stadium: "Vancouver", phase: "Grupo" },
  { id: 67, date: "2026-06-27", time: "15:00", group: "L", home: "Panamá", away: "Inglaterra", stadium: "Nueva York/Nueva Jersey", phase: "Grupo" },
  { id: 68, date: "2026-06-27", time: "15:00", group: "L", home: "Croacia", away: "Ghana", stadium: "Filadelfia", phase: "Grupo" },
  { id: 69, date: "2026-06-27", time: "17:30", group: "K", home: "Colombia", away: "Portugal", stadium: "Miami", phase: "Grupo" },
  { id: 70, date: "2026-06-27", time: "17:30", group: "K", home: "RD Congo", away: "Uzbekistán", stadium: "Atlanta", phase: "Grupo" },
  { id: 71, date: "2026-06-27", time: "20:00", group: "J", home: "Argelia", away: "Austria", stadium: "Kansas City", phase: "Grupo" },
  { id: 72, date: "2026-06-27", time: "20:00", group: "J", home: "Jordania", away: "Argentina", stadium: "Dallas", phase: "Grupo" },
  { id: 73, date: "2026-06-28", time: "11:00", group: null, home: "TBD", away: "TBD", stadium: "Los Angeles", phase: "Dieciseisavos" },
  { id: 74, date: "2026-06-29", time: "11:00", group: null, home: "TBD", away: "TBD", stadium: "Houston", phase: "Dieciseisavos" },
  { id: 75, date: "2026-06-29", time: "14:30", group: null, home: "TBD", away: "TBD", stadium: "Boston", phase: "Dieciseisavos" },
  { id: 76, date: "2026-06-29", time: "19:00", group: null, home: "TBD", away: "TBD", stadium: "Monterrey", phase: "Dieciseisavos" },
  { id: 77, date: "2026-06-30", time: "11:00", group: null, home: "TBD", away: "TBD", stadium: "Dallas", phase: "Dieciseisavos" },
  { id: 78, date: "2026-06-30", time: "15:00", group: null, home: "TBD", away: "TBD", stadium: "Nueva York/Nueva Jersey", phase: "Dieciseisavos" },
  { id: 79, date: "2026-06-30", time: "19:00", group: null, home: "TBD", away: "TBD", stadium: "Ciudad de México", phase: "Dieciseisavos" },
  { id: 80, date: "2026-07-01", time: "10:00", group: null, home: "TBD", away: "TBD", stadium: "Atlanta", phase: "Dieciseisavos" },
  { id: 81, date: "2026-07-01", time: "14:00", group: null, home: "TBD", away: "TBD", stadium: "Seattle", phase: "Dieciseisavos" },
  { id: 82, date: "2026-07-01", time: "18:00", group: null, home: "TBD", away: "TBD", stadium: "San Francisco", phase: "Dieciseisavos" },
  { id: 83, date: "2026-07-02", time: "13:00", group: null, home: "TBD", away: "TBD", stadium: "Los Angeles", phase: "Dieciseisavos" },
  { id: 84, date: "2026-07-02", time: "17:00", group: null, home: "TBD", away: "TBD", stadium: "Toronto", phase: "Dieciseisavos" },
  { id: 85, date: "2026-07-02", time: "21:00", group: null, home: "TBD", away: "TBD", stadium: "Vancouver", phase: "Dieciseisavos" },
  { id: 86, date: "2026-07-03", time: "12:00", group: null, home: "TBD", away: "TBD", stadium: "Dallas", phase: "Dieciseisavos" },
  { id: 87, date: "2026-07-03", time: "16:00", group: null, home: "TBD", away: "TBD", stadium: "Miami", phase: "Dieciseisavos" },
  { id: 88, date: "2026-07-03", time: "19:30", group: null, home: "TBD", away: "TBD", stadium: "Kansas City", phase: "Dieciseisavos" },
  { id: 89, date: "2026-07-04", time: "11:00", group: null, home: "TBD", away: "TBD", stadium: "Houston", phase: "Octavos" },
  { id: 90, date: "2026-07-04", time: "15:00", group: null, home: "TBD", away: "TBD", stadium: "Filadelfia", phase: "Octavos" },
  { id: 91, date: "2026-07-05", time: "14:00", group: null, home: "TBD", away: "TBD", stadium: "Nueva York/Nueva Jersey", phase: "Octavos" },
  { id: 92, date: "2026-07-05", time: "18:00", group: null, home: "TBD", away: "TBD", stadium: "Ciudad de México", phase: "Octavos" },
  { id: 93, date: "2026-07-06", time: "13:00", group: null, home: "TBD", away: "TBD", stadium: "Dallas", phase: "Octavos" },
  { id: 94, date: "2026-07-06", time: "18:00", group: null, home: "TBD", away: "TBD", stadium: "Seattle", phase: "Octavos" },
  { id: 95, date: "2026-07-07", time: "10:00", group: null, home: "TBD", away: "TBD", stadium: "Atlanta", phase: "Octavos" },
  { id: 96, date: "2026-07-07", time: "14:00", group: null, home: "TBD", away: "TBD", stadium: "Vancouver", phase: "Octavos" },
  { id: 97, date: "2026-07-09", time: "14:00", group: null, home: "TBD", away: "TBD", stadium: "Boston", phase: "Cuartos" },
  { id: 98, date: "2026-07-10", time: "13:00", group: null, home: "TBD", away: "TBD", stadium: "Los Angeles", phase: "Cuartos" },
  { id: 99, date: "2026-07-11", time: "15:00", group: null, home: "TBD", away: "TBD", stadium: "Miami", phase: "Cuartos" },
  { id: 100, date: "2026-07-11", time: "18:00", group: null, home: "TBD", away: "TBD", stadium: "Kansas City", phase: "Cuartos" },
  { id: 101, date: "2026-07-14", time: "12:00", group: null, home: "TBD", away: "TBD", stadium: "Dallas", phase: "Semifinal" },
  { id: 102, date: "2026-07-15", time: "13:00", group: null, home: "TBD", away: "TBD", stadium: "Atlanta", phase: "Semifinal" },
  { id: 103, date: "2026-07-18", time: "15:00", group: null, home: "TBD", away: "TBD", stadium: "Miami", phase: "Tercer lugar" },
  { id: 104, date: "2026-07-19", time: "13:00", group: null, home: "TBD", away: "TBD", stadium: "Nueva York/Nueva Jersey", phase: "Final" },
];

const FLAGS = {
  "México": "🇲🇽", "Sudáfrica": "🇿🇦", "Corea del Sur": "🇰🇷", "Chequia": "🇨🇿",
  "Canadá": "🇨🇦", "Bosnia y Herzegovina": "🇧🇦", "Estados Unidos": "🇺🇸", "Paraguay": "🇵🇾",
  "Qatar": "🇶🇦", "Suiza": "🇨🇭", "Brasil": "🇧🇷", "Marruecos": "🇲🇦",
  "Haití": "🇭🇹", "Escocia": "🏴󠁧󠁢󠁳󠁣󠁴󠁿", "Australia": "🇦🇺", "Turquía": "🇹🇷",
  "Alemania": "🇩🇪", "Curazao": "🇨🇼", "Países Bajos": "🇳🇱", "Japón": "🇯🇵",
  "Costa de Marfil": "🇨🇮", "Ecuador": "🇪🇨", "Suecia": "🇸🇪", "Túnez": "🇹🇳",
  "España": "🇪🇸", "Cabo Verde": "🇨🇻", "Bélgica": "🇧🇪", "Egipto": "🇪🇬",
  "Arabia Saudita": "🇸🇦", "Uruguay": "🇺🇾", "Irán": "🇮🇷", "Nueva Zelanda": "🇳🇿",
  "Francia": "🇫🇷", "Senegal": "🇸🇳", "Irak": "🇮🇶", "Noruega": "🇳🇴",
  "Argentina": "🇦🇷", "Argelia": "🇩🇿", "Austria": "🇦🇹", "Jordania": "🇯🇴",
  "Portugal": "🇵🇹", "RD Congo": "🇨🇩", "Inglaterra": "🏴󠁧󠁢󠁥󠁮󠁧󠁿", "Croacia": "🇭🇷",
  "Ghana": "🇬🇭", "Panamá": "🇵🇦", "Uzbekistán": "🇺🇿", "Colombia": "🇨🇴",
  "TBD": "🏳️",
};

const PHASE_COLORS = {
  "Grupo": "#3b82f6",
  "Dieciseisavos": "#8b5cf6",
  "Octavos": "#f59e0b",
  "Cuartos": "#ef4444",
  "Semifinal": "#ec4899",
  "Tercer lugar": "#10b981",
  "Final": "#f97316",
};

const GROUPS = ["A","B","C","D","E","F","G","H","I","J","K","L"];

const ALL_TEAMS = [...new Set(MATCHES.flatMap(m => [m.home, m.away]).filter(t => t !== "TBD"))].sort();

function formatDate(dateStr) {
  const d = new Date(dateStr + "T12:00:00");
  return d.toLocaleDateString("es-MX", { weekday: "long", day: "numeric", month: "long" });
}

function groupByDate(matches) {
  return matches.reduce((acc, m) => {
    if (!acc[m.date]) acc[m.date] = [];
    acc[m.date].push(m);
    return acc;
  }, {});
}

export default function Mundial2026() {
  const [activeTab, setActiveTab] = useState("calendario");
  const [filterGroup, setFilterGroup] = useState("todos");
  const [filterPhase, setFilterPhase] = useState("todos");
  const [filterTeam, setFilterTeam] = useState("todos");
  const [searchTeam, setSearchTeam] = useState("");
  const [showTeamDropdown, setShowTeamDropdown] = useState(false);
  const dropdownRef = useRef(null);

  useEffect(() => {
    function handleClick(e) {
      if (dropdownRef.current && !dropdownRef.current.contains(e.target)) setShowTeamDropdown(false);
    }
    document.addEventListener("mousedown", handleClick);
    return () => document.removeEventListener("mousedown", handleClick);
  }, []);

  const phases = ["todos", ...Object.keys(PHASE_COLORS)];

  const filteredMatches = MATCHES.filter(m => {
    if (filterGroup !== "todos" && m.group !== filterGroup) return false;
    if (filterPhase !== "todos" && m.phase !== filterPhase) return false;
    if (filterTeam !== "todos" && m.home !== filterTeam && m.away !== filterTeam) return false;
    return true;
  });

  const grouped = groupByDate(filteredMatches);
  const sortedDates = Object.keys(grouped).sort();

  const teamMatches = filterTeam !== "todos"
    ? MATCHES.filter(m => m.home === filterTeam || m.away === filterTeam)
    : [];

  const filteredTeams = ALL_TEAMS.filter(t =>
    t.toLowerCase().includes(searchTeam.toLowerCase())
  );

  // Stats for groups tab
  const groupStats = GROUPS.map(g => {
    const ms = MATCHES.filter(m => m.group === g && m.phase === "Grupo");
    const teams = [...new Set(ms.flatMap(m => [m.home, m.away]))];
    return { group: g, teams, matchCount: ms.length };
  });

  return (
    <div style={{
      minHeight: "100vh",
      background: "#060a14",
      fontFamily: "'Barlow Condensed', 'Barlow', sans-serif",
      color: "#e8eaf0",
    }}>
      <style>{`
        @import url('https://fonts.googleapis.com/css2?family=Barlow+Condensed:wght@400;600;700;800;900&family=Barlow:wght@400;500;600&display=swap');
        * { box-sizing: border-box; margin: 0; padding: 0; }
        ::-webkit-scrollbar { width: 4px; }
        ::-webkit-scrollbar-track { background: #0d1220; }
        ::-webkit-scrollbar-thumb { background: #1e3a5f; border-radius: 2px; }
        .match-card {
          background: linear-gradient(135deg, #0d1828 0%, #0a1520 100%);
          border: 1px solid #1a2d4a;
          border-radius: 12px;
          padding: 16px 20px;
          transition: all 0.2s ease;
          position: relative;
          overflow: hidden;
        }
        .match-card::before {
          content: '';
          position: absolute;
          left: 0; top: 0; bottom: 0;
          width: 3px;
          border-radius: 3px 0 0 3px;
        }
        .match-card:hover {
          border-color: #2a4a7a;
          transform: translateY(-1px);
          box-shadow: 0 8px 32px rgba(0,0,0,0.4);
        }
        .tab-btn {
          background: transparent;
          border: none;
          color: #5a7a9a;
          font-family: 'Barlow Condensed', sans-serif;
          font-size: 15px;
          font-weight: 700;
          letter-spacing: 0.08em;
          text-transform: uppercase;
          padding: 10px 20px;
          cursor: pointer;
          transition: all 0.2s;
          border-bottom: 2px solid transparent;
          white-space: nowrap;
        }
        .tab-btn.active {
          color: #e8eaf0;
          border-bottom-color: #3b82f6;
        }
        .tab-btn:hover:not(.active) { color: #94b4d0; }
        .filter-pill {
          background: #0d1828;
          border: 1px solid #1a2d4a;
          border-radius: 20px;
          color: #7a9ab8;
          font-family: 'Barlow Condensed', sans-serif;
          font-size: 13px;
          font-weight: 600;
          letter-spacing: 0.05em;
          padding: 5px 14px;
          cursor: pointer;
          transition: all 0.15s;
          white-space: nowrap;
        }
        .filter-pill.active {
          background: #1a3a6a;
          border-color: #3b82f6;
          color: #e8eaf0;
        }
        .filter-pill:hover:not(.active) { border-color: #2a4a7a; color: #b0c8e0; }
        .date-header {
          font-family: 'Barlow Condensed', sans-serif;
          font-size: 13px;
          font-weight: 700;
          letter-spacing: 0.15em;
          text-transform: uppercase;
          color: #4a6a8a;
          padding: 6px 0 10px;
          border-bottom: 1px solid #0f1e30;
          margin-bottom: 12px;
        }
        .team-name {
          font-family: 'Barlow Condensed', sans-serif;
          font-size: 17px;
          font-weight: 700;
          letter-spacing: 0.03em;
        }
        .vs-badge {
          background: #0a1520;
          border: 1px solid #1a2d4a;
          border-radius: 6px;
          padding: 4px 10px;
          font-size: 11px;
          font-weight: 800;
          letter-spacing: 0.1em;
          color: #4a6a8a;
        }
        .group-badge {
          font-size: 11px;
          font-weight: 800;
          letter-spacing: 0.1em;
          padding: 2px 8px;
          border-radius: 4px;
          background: rgba(59,130,246,0.15);
          color: #60a0e0;
          border: 1px solid rgba(59,130,246,0.2);
        }
        .phase-dot {
          width: 8px; height: 8px;
          border-radius: 50%;
          display: inline-block;
          margin-right: 5px;
        }
        .team-select-input {
          background: #0d1828;
          border: 1px solid #1a2d4a;
          border-radius: 8px;
          color: #e8eaf0;
          font-family: 'Barlow Condensed', sans-serif;
          font-size: 14px;
          padding: 8px 14px;
          width: 220px;
          outline: none;
        }
        .team-select-input:focus { border-color: #3b82f6; }
        .team-dropdown {
          position: absolute;
          top: calc(100% + 4px);
          left: 0;
          width: 220px;
          background: #0d1828;
          border: 1px solid #1a2d4a;
          border-radius: 8px;
          z-index: 100;
          max-height: 220px;
          overflow-y: auto;
          box-shadow: 0 8px 24px rgba(0,0,0,0.5);
        }
        .team-option {
          padding: 8px 14px;
          cursor: pointer;
          font-family: 'Barlow Condensed', sans-serif;
          font-size: 14px;
          font-weight: 600;
          transition: background 0.1s;
        }
        .team-option:hover { background: #1a2d4a; }
        .stat-card {
          background: linear-gradient(135deg, #0d1828 0%, #0a1520 100%);
          border: 1px solid #1a2d4a;
          border-radius: 12px;
          padding: 18px 20px;
        }
        .scroll-x { overflow-x: auto; -webkit-overflow-scrolling: touch; }
        @keyframes fadeIn { from { opacity:0; transform:translateY(8px); } to { opacity:1; transform:none; } }
        .animate-in { animation: fadeIn 0.3s ease forwards; }
      `}</style>

      {/* Header */}
      <div style={{
        background: "linear-gradient(180deg, #061228 0%, #060a14 100%)",
        borderBottom: "1px solid #0f1e30",
        padding: "0 20px",
      }}>
        <div style={{ maxWidth: 900, margin: "0 auto" }}>
          <div style={{
            display: "flex", alignItems: "center", gap: 16,
            padding: "20px 0 16px",
          }}>
            <div style={{
              background: "linear-gradient(135deg, #1a4a9a, #0a2a6a)",
              borderRadius: 10,
              padding: "8px 14px",
              fontSize: 28,
              lineHeight: 1,
              border: "1px solid #2a4a8a",
            }}>⚽</div>
            <div>
              <div style={{
                fontFamily: "'Barlow Condensed', sans-serif",
                fontSize: 28,
                fontWeight: 900,
                letterSpacing: "0.05em",
                textTransform: "uppercase",
                lineHeight: 1,
                color: "#ffffff",
              }}>Copa Mundial <span style={{ color: "#3b82f6" }}>2026</span></div>
              <div style={{ fontSize: 12, color: "#4a6a8a", letterSpacing: "0.1em", fontWeight: 600, marginTop: 2 }}>
                USA · CANADÁ · MÉXICO &nbsp;·&nbsp; 104 PARTIDOS
              </div>
            </div>
          </div>

          {/* Tabs */}
          <div style={{ display: "flex", gap: 0, overflowX: "auto" }}>
            {[
              { id: "calendario", label: "📅 Calendario" },
              { id: "grupos", label: "🏆 Grupos" },
              { id: "equipos", label: "🔍 Mi Equipo" },
            ].map(tab => (
              <button key={tab.id} className={`tab-btn ${activeTab === tab.id ? "active" : ""}`}
                onClick={() => setActiveTab(tab.id)}>
                {tab.label}
              </button>
            ))}
          </div>
        </div>
      </div>

      <div style={{ maxWidth: 900, margin: "0 auto", padding: "20px 16px 60px" }}>

        {/* ── CALENDARIO TAB ── */}
        {activeTab === "calendario" && (
          <div className="animate-in">
            {/* Filters */}
            <div style={{ marginBottom: 20 }}>
              <div style={{ fontSize: 11, letterSpacing: "0.12em", fontWeight: 700, color: "#4a6a8a", textTransform: "uppercase", marginBottom: 8 }}>Fase</div>
              <div className="scroll-x" style={{ display: "flex", gap: 6, paddingBottom: 4 }}>
                {phases.map(p => (
                  <button key={p} className={`filter-pill ${filterPhase === p ? "active" : ""}`}
                    onClick={() => setFilterPhase(p)} style={p !== "todos" ? { borderLeftColor: PHASE_COLORS[p] } : {}}>
                    {p === "todos" ? "Todos" : p}
                  </button>
                ))}
              </div>
              {filterPhase === "Grupo" && (
                <div style={{ marginTop: 10 }}>
                  <div style={{ fontSize: 11, letterSpacing: "0.12em", fontWeight: 700, color: "#4a6a8a", textTransform: "uppercase", marginBottom: 8 }}>Grupo</div>
                  <div className="scroll-x" style={{ display: "flex", gap: 6, paddingBottom: 4 }}>
                    {["todos", ...GROUPS].map(g => (
                      <button key={g} className={`filter-pill ${filterGroup === g ? "active" : ""}`}
                        onClick={() => setFilterGroup(g)}>
                        {g === "todos" ? "Todos" : `Grupo ${g}`}
                      </button>
                    ))}
                  </div>
                </div>
              )}
            </div>

            {/* Match count */}
            <div style={{ fontSize: 12, color: "#4a6a8a", marginBottom: 16, letterSpacing: "0.05em" }}>
              <span style={{ color: "#3b82f6", fontWeight: 700 }}>{filteredMatches.length}</span> partidos encontrados
            </div>

            {/* Matches */}
            {sortedDates.length === 0 && (
              <div style={{ textAlign: "center", color: "#4a6a8a", padding: "60px 0", fontSize: 16 }}>
                No hay partidos con estos filtros
              </div>
            )}

            {sortedDates.map(date => (
              <div key={date} style={{ marginBottom: 24 }}>
                <div className="date-header">{formatDate(date)}</div>
                <div style={{ display: "flex", flexDirection: "column", gap: 8 }}>
                  {grouped[date].map(m => (
                    <MatchCard key={m.id} match={m} />
                  ))}
                </div>
              </div>
            ))}
          </div>
        )}

        {/* ── GRUPOS TAB ── */}
        {activeTab === "grupos" && (
          <div className="animate-in">
            <div style={{
              display: "grid",
              gridTemplateColumns: "repeat(auto-fill, minmax(260px, 1fr))",
              gap: 12,
            }}>
              {groupStats.map(({ group, teams }) => (
                <div key={group} className="stat-card">
                  <div style={{
                    fontFamily: "'Barlow Condensed', sans-serif",
                    fontSize: 22,
                    fontWeight: 900,
                    letterSpacing: "0.05em",
                    marginBottom: 12,
                    color: "#ffffff",
                  }}>
                    <span style={{ color: "#3b82f6" }}>GRUPO</span> {group}
                  </div>
                  <div style={{ display: "flex", flexDirection: "column", gap: 6 }}>
                    {teams.map(team => (
                      <div key={team} style={{
                        display: "flex", alignItems: "center", gap: 8,
                        background: "#060e1a",
                        borderRadius: 8,
                        padding: "7px 12px",
                        border: "1px solid #111f30",
                      }}>
                        <span style={{ fontSize: 18 }}>{FLAGS[team] || "🏳️"}</span>
                        <span style={{
                          fontFamily: "'Barlow Condensed', sans-serif",
                          fontWeight: 700, fontSize: 15,
                          letterSpacing: "0.02em",
                        }}>{team}</span>
                      </div>
                    ))}
                  </div>
                  <div style={{
                    marginTop: 10,
                    fontSize: 11,
                    color: "#4a6a8a",
                    letterSpacing: "0.08em",
                    fontWeight: 600,
                    textTransform: "uppercase",
                  }}>
                    {MATCHES.filter(m => m.group === group).length} partidos
                  </div>
                </div>
              ))}
            </div>
          </div>
        )}

        {/* ── MI EQUIPO TAB ── */}
        {activeTab === "equipos" && (
          <div className="animate-in">
            <div style={{ marginBottom: 20 }}>
              <div style={{ fontSize: 11, letterSpacing: "0.12em", fontWeight: 700, color: "#4a6a8a", textTransform: "uppercase", marginBottom: 10 }}>
                Busca tu selección
              </div>
              <div ref={dropdownRef} style={{ position: "relative", display: "inline-block" }}>
                <input
                  className="team-select-input"
                  placeholder="🔍 Buscar equipo..."
                  value={searchTeam}
                  onFocus={() => setShowTeamDropdown(true)}
                  onChange={e => { setSearchTeam(e.target.value); setShowTeamDropdown(true); }}
                />
                {showTeamDropdown && filteredTeams.length > 0 && (
                  <div className="team-dropdown">
                    <div className="team-option" style={{ color: "#4a6a8a" }}
                      onClick={() => { setFilterTeam("todos"); setSearchTeam(""); setShowTeamDropdown(false); }}>
                      — Ver todos —
                    </div>
                    {filteredTeams.map(t => (
                      <div key={t} className="team-option"
                        onClick={() => { setFilterTeam(t); setSearchTeam(t); setShowTeamDropdown(false); }}>
                        {FLAGS[t]} {t}
                      </div>
                    ))}
                  </div>
                )}
              </div>
            </div>

            {filterTeam !== "todos" ? (
              <div>
                <div style={{
                  display: "flex", alignItems: "center", gap: 12,
                  marginBottom: 20,
                  background: "linear-gradient(135deg, #0d1828, #0a1520)",
                  border: "1px solid #1a2d4a",
                  borderRadius: 12,
                  padding: "16px 20px",
                }}>
                  <span style={{ fontSize: 36 }}>{FLAGS[filterTeam]}</span>
                  <div>
                    <div style={{ fontFamily: "'Barlow Condensed', sans-serif", fontSize: 24, fontWeight: 900, textTransform: "uppercase" }}>
                      {filterTeam}
                    </div>
                    <div style={{ fontSize: 12, color: "#4a6a8a", marginTop: 2 }}>
                      {teamMatches.length} partido{teamMatches.length !== 1 ? "s" : ""} en el torneo
                    </div>
                  </div>
                </div>

                <div style={{ display: "flex", flexDirection: "column", gap: 8 }}>
                  {teamMatches.map(m => (
                    <MatchCard key={m.id} match={m} highlight={filterTeam} />
                  ))}
                </div>
              </div>
            ) : (
              <div style={{ textAlign: "center", color: "#4a6a8a", padding: "60px 0" }}>
                <div style={{ fontSize: 48, marginBottom: 12 }}>⚽</div>
                <div style={{ fontSize: 16, fontWeight: 600 }}>Busca una selección para ver sus partidos</div>
              </div>
            )}
          </div>
        )}
      </div>
    </div>
  );
}

function MatchCard({ match: m, highlight }) {
  const phaseColor = PHASE_COLORS[m.phase] || "#3b82f6";
  const isTBD = m.home === "TBD";

  return (
    <div className="match-card" style={{ "--phase-color": phaseColor }}>
      <style>{`.match-card::before { background: var(--phase-color, #3b82f6); }`}</style>
      <div style={{ display: "flex", alignItems: "center", gap: 10 }}>
        {/* Phase & Group */}
        <div style={{ minWidth: 0, flex: "0 0 auto" }}>
          {m.group && <span className="group-badge">G{m.group}</span>}
          {!m.group && (
            <span style={{
              fontSize: 10, fontWeight: 800, letterSpacing: "0.08em",
              padding: "2px 7px", borderRadius: 4,
              background: `${phaseColor}22`, color: phaseColor,
              border: `1px solid ${phaseColor}44`,
            }}>{m.phase.toUpperCase()}</span>
          )}
        </div>

        {/* Time */}
        <div style={{
          fontFamily: "'Barlow Condensed', sans-serif",
          fontSize: 15, fontWeight: 700, color: "#60a0e0",
          minWidth: 50,
        }}>{m.time}</div>

        {/* Teams */}
        <div style={{ flex: 1, display: "flex", alignItems: "center", gap: 8, minWidth: 0 }}>
          <div style={{ display: "flex", alignItems: "center", gap: 6, flex: 1, minWidth: 0, justifyContent: "flex-end" }}>
            <span className="team-name" style={{
              textAlign: "right",
              color: highlight === m.home ? "#ffffff" : "#c8d8e8",
              textOverflow: "ellipsis", overflow: "hidden", whiteSpace: "nowrap",
            }}>{m.home}</span>
            <span style={{ fontSize: 20, flex: "0 0 auto" }}>{FLAGS[m.home] || "🏳️"}</span>
          </div>
          <span className="vs-badge">VS</span>
          <div style={{ display: "flex", alignItems: "center", gap: 6, flex: 1, minWidth: 0 }}>
            <span style={{ fontSize: 20, flex: "0 0 auto" }}>{FLAGS[m.away] || "🏳️"}</span>
            <span className="team-name" style={{
              color: highlight === m.away ? "#ffffff" : "#c8d8e8",
              textOverflow: "ellipsis", overflow: "hidden", whiteSpace: "nowrap",
            }}>{m.away}</span>
          </div>
        </div>

        {/* Stadium */}
        <div style={{
          fontSize: 11, color: "#4a6a8a", textAlign: "right",
          flex: "0 0 auto", display: "none",
          fontWeight: 600, letterSpacing: "0.03em",
        }}
          className="stadium-label">
          📍 {m.stadium}
        </div>
      </div>

      {/* Stadium row for mobile */}
      <div style={{ marginTop: 6, paddingLeft: 60, fontSize: 11, color: "#3a5a7a", fontWeight: 600, letterSpacing: "0.03em" }}>
        📍 {m.stadium}
      </div>
    </div>
  );
}
