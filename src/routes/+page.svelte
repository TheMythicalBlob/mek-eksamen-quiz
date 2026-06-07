<svelte:options runes={false} />

<script lang="js">
  import { onMount } from 'svelte';
  import { browser } from '$app/environment';

  const STORAGE_KEY = 'manufacturingExamTrainerV26';

  const questions = [
    { id: 1, q: 'Why is a casting pattern made slightly larger than the final product?', options: ['To reduce machining cost', 'To compensate for shrinkage during cooling', 'To improve appearance', 'To increase weight'], answer: 'To compensate for shrinkage during cooling' },
    { id: 2, q: 'What is a major advantage of casting?', options: ['It reduces the number of machining processes', 'It is good for complex geometries and cavities', 'It only works for simple shapes', 'It produces no waste at all'], answer: 'It is good for complex geometries and cavities' },
    { id: 3, q: 'How does dye penetrant testing reveal surface cracks?', options: ['By heating the component', 'By using magnetic fields', 'By drawing dye out of cracks with a developer', 'By applying ultrasonic waves'], answer: 'By drawing dye out of cracks with a developer' },
    { id: 4, q: 'What is a consequence of poor design for manufacture?', options: ['Slower production', 'Higher costs', 'Higher scrap rates', 'All the stated answers'], answer: 'All the stated answers' },
    { id: 5, q: 'What is recrystallization?', options: ['The melting of a metal', 'The formation of new crystallites within a metal', 'The removal of impurities from a metal', 'The solidification of molten metal'], answer: 'The formation of new crystallites within a metal' },
    { id: 6, q: 'What is an advantage of investment casting compared to sand casting?', options: ['Lower precision', 'Better tolerances for intricate parts', 'Lower production cost for all cases', 'No mould destruction required'], answer: 'Better tolerances for intricate parts' },
    { id: 7, q: 'Which of the following is NOT an example of “X” in Design for X?', options: ['Manufacturing', 'Assembly', 'Customers', 'Quality'], answer: 'Customers' },
    { id: 8, q: 'In rolling, the thickness of the metal is controlled by:', options: ['The temperature only', 'The speed of the rollers', 'The gap between the rollers', 'The width of the rollers'], answer: 'The gap between the rollers' },
    { id: 9, q: 'What happens in CNC production when features are very deep and narrow?', options: ['Tools become more rigid', 'Tools cannot reach easily', 'Dimensioning becomes harder', 'Less material is wasted'], answer: 'Tools cannot reach easily' },
    { id: 10, q: 'What is another name for metal shearing?', options: ['Forging', 'Blanking', 'Rolling', 'Sintering'], answer: 'Blanking' },
    { id: 11, q: 'How does wire drawing differ from extrusion?', options: ['Material is pulled through a die rather than pushed', 'It uses molten metal', 'It requires no die', 'It only works on plastics'], answer: 'Material is pulled through a die rather than pushed' },
    { id: 12, q: 'Which is NOT a manufacturing constraint?', options: ['Material behavior', 'Tooling requirements', 'Design for assembly', 'Production quantity'], answer: 'Design for assembly' },
    { id: 13, q: 'What is the purpose of compaction in powder metallurgy?', options: ['To melt the powder', 'To force powder into the desired shape', 'To remove impurities chemically', 'To polish the component'], answer: 'To force powder into the desired shape' },
    { id: 14, q: 'What happens during sintering?', options: ['The powder melts and fuses', 'The powder is cooled rapidly to form the shape', 'Powder particles bond into a solid object below melting temperature', 'The material is compacted into shape'], answer: 'Powder particles bond into a solid object below melting temperature' },
    { id: 15, q: 'What is a billet in extrusion?', options: ['A finished product', 'A cutting tool', 'A heated piece of metal forced through a die', 'A type of roller'], answer: 'A heated piece of metal forced through a die' },
    { id: 16, q: 'Why are risers used in casting?', options: ['To reduce mould size', 'To prevent shrinkage cavities during cooling', 'To polish the surface', 'To improve surface finish'], answer: 'To prevent shrinkage cavities during cooling' },
    { id: 17, q: 'What is the “drag” in sand casting?', options: ['The top half of the mould', 'The bottom half of the mould', 'The sprue', 'The gate'], answer: 'The bottom half of the mould' },
    { id: 18, q: 'Which type of component is suitable for magnetic particle inspection?', options: ['Metal components', 'Non-magnetic components', 'Ferrous components', 'Non-ferrous components'], answer: 'Ferrous components' },
    { id: 19, q: 'Stretch forming is commonly used to manufacture:', options: ['Bolts and screws', 'Producing sheet metals', 'Large panels for cars and aircraft', 'Bottles and containers'], answer: 'Large panels for cars and aircraft' },
    { id: 20, q: 'Why is coolant used in sawing and grinding?', options: ['To increase friction', 'To reduce thermal damage', 'To increase surface finish', 'To change material color'], answer: 'To reduce thermal damage' },
    { id: 21, q: 'In milling, what rotates?', options: ['The workpiece', 'The tool', 'Both equally', 'The operator chooses'], answer: 'The tool' },
    { id: 22, q: 'In machining, what is the “workpiece”?', options: ['The cutting tool', 'The machine', 'The material being shaped', 'The coolant'], answer: 'The material being shaped' },
    { id: 23, q: 'What is a key advantage of down (climb) milling?', options: ['Lower cost machines required', 'A duller tool may be used', 'Smoother surface finish', 'Faster operation'], answer: 'Smoother surface finish' },
    { id: 24, q: 'How is a simple leak test often performed?', options: ['Heating the component until it glows', 'Immersing a pressurized component in water and looking for bubbles', 'Using a magnet and iron powder', 'Measuring its dimensions with a caliper'], answer: 'Immersing a pressurized component in water and looking for bubbles' },
    { id: 25, q: 'What is the primary purpose of quality control in manufacturing?', options: ['To increase production speed only', 'To inspect products and improve production quality through feedback', 'To eliminate all manufacturing costs', 'To design new products'], answer: 'To inspect products and improve production quality through feedback' },
    { id: 26, q: 'What is a feature of CO₂ moulding?', options: ['Sand is hardened using carbon dioxide', 'Prevents metals from oxidizing', 'Has better temperature control', 'Has better surface finishes'], answer: 'Sand is hardened using carbon dioxide' },
    { id: 27, q: 'Which tool is commonly used for measuring angles by hand?', options: ['Micrometer', 'Vernier caliper', 'Sine bar', 'Steel rule'], answer: 'Sine bar' },
    { id: 28, q: 'What does a high chip thickness ratio indicate?', options: ['Easy machining', 'Poor surface finish', 'Difficult-to-machine material', 'Low cutting speed'], answer: 'Easy machining' },
    { id: 29, q: 'In a GO gauge inspection, what should happen?', options: ['The component must not fit', 'The component must pass the gauge', 'The component must fit perfectly', 'The component passes with lubrication'], answer: 'The component must pass the gauge' },
    { id: 30, q: 'What is drilling primarily used for?', options: ['Creating flat surfaces', 'Cutting slots', 'Creating cylindrical holes', 'Polishing surfaces'], answer: 'Creating cylindrical holes' },
    { id: 31, q: 'When are most manufacturing costs determined?', options: ['During assembly', 'During testing', 'During design', 'During production'], answer: 'During design' },
    { id: 32, q: 'In sand casting, what is the “cope”?', options: ['The pouring basin', 'The bottom half of the mould', 'The top half of the mould', 'The riser'], answer: 'The top half of the mould' },
    { id: 33, q: 'What is slip casting used for?', options: ['Machining titanium', 'Producing thermoplastics', 'Shaping ceramics using a slurry', 'Producing CNC components'], answer: 'Shaping ceramics using a slurry' },
    { id: 34, q: 'Which is a benefit of cold working?', options: ['Increased ductility', 'Reduced strength', 'Improved tolerances and increased hardness', 'Elimination of brittleness'], answer: 'Improved tolerances and increased hardness' },
    { id: 35, q: 'Which of the following is a sheet metal forming process?', options: ['Investment casting', 'Bending', 'Sintering', 'Grinding'], answer: 'Bending' },
    { id: 36, q: 'What is the function of runners in a casting system?', options: ['Heating the mould', 'Distributing molten metal through the mould', 'Removing air bubbles', 'Increasing shrinkage'], answer: 'Distributing molten metal through the mould' },
    { id: 37, q: 'What does process capability measure?', options: ['The maximum machine speed', 'The proportion of components produced within specification', 'The number of operators required', 'The cost of raw materials'], answer: 'The proportion of components produced within specification' },
    { id: 38, q: 'Why is die casting often suited for aluminum parts?', options: ['Aluminum has a low melting point', 'Aluminum is very brittle', 'Aluminum cannot be machined', 'Aluminum does not shrink'], answer: 'Aluminum has a low melting point' },
    { id: 39, q: 'What is a major advantage of a Coordinate Measuring Machine (CMM)?', options: ['It can melt components for testing', 'It can measure tolerances to approximately 0.004 mm', 'It requires no computer', 'The only way measures angles precisely'], answer: 'It can measure tolerances to approximately 0.004 mm' },
    { id: 40, q: 'What is the main concern with tolerances?', options: ['They are always too loose', 'They don’t affect cost', 'Over-tolerancing increases cost and complexity', 'They only matter in prototypes'], answer: 'Over-tolerancing increases cost and complexity' },
    { id: 41, q: 'Which is a limitation of CNC machining?', options: ['Imprecise', 'No automation', 'High material wastage', 'Cannot cut metals'], answer: 'High material wastage' },
    { id: 42, q: 'What does feed rate describe?', options: ['Tool rotation speed', 'Speed of material removal', 'Speed at which tool and workpiece move relative to each other', 'The speed the tool moves translationally'], answer: 'Speed at which tool and workpiece move relative to each other' },
    { id: 43, q: 'What is a key advantage of Electrochemical Machining (ECM)?', options: ['Low energy use', 'Lower tool wear', 'No thermal damage and smooth finish', 'Works on all materials'], answer: 'No thermal damage and smooth finish' },
    { id: 44, q: 'What is casting?', options: ['Removing material using cutting tools', 'Compressing powders into shape', 'Melting metal and pouring it into a mould', 'Stretching metal into sheets'], answer: 'Melting metal and pouring it into a mould' },
    { id: 45, q: 'What is a benefit of using standard parts and modular design?', options: ['Lower manufacturing costs', 'Easier assembly', 'Lower cost with higher volume', 'More specialized designs'], answer: 'Lower manufacturing costs' },
    { id: 46, q: 'Which process is commonly associated with a blacksmith shaping heated metal?', options: ['Rolling', 'Extrusion', 'Open die forging', 'Deep drawing'], answer: 'Open die forging' },
    { id: 47, q: 'In plastic deformation processes, the material is generally:', options: ['A gas', 'A liquid', 'In a solid state', 'A powder'], answer: 'In a solid state' },
    { id: 48, q: 'What does "plastic deformation" mean in manufacturing?', options: ['Shaping plastic materials only', 'Temporary deformation that disappears when the load is removed', 'Permanent shape change of a material under load', 'Melting a material into a mould'], answer: 'Permanent shape change of a material under load' },
    { id: 49, q: 'Which of the following is NOT a key focus of DFM?', options: ['Geometry', 'Material selection', 'Production processes', 'Marketing strategy'], answer: 'Marketing strategy' },
    { id: 50, q: 'What does CNC stand for?', options: ['Computer Numerical Control', 'Central Network Control', 'Computerized Node Cutting', 'Controlled Numerical Circuit'], answer: 'Computer Numerical Control' },
    { id: 51, q: 'Why is statistical process control often based on random sampling?', options: ['Testing every product is usually too expensive', 'Statistics only works with random samples', 'Regulations may prohibit full inspection', 'Random sampling always finds every defect'], answer: 'Testing every product is usually too expensive' },
    { id: 52, q: 'What can happen if thick and thin sections cool unevenly?', options: ['Faster machining', 'Increased ductility', 'Thermal stress and shrinkage cavities', 'Improved surface finish'], answer: 'Thermal stress and shrinkage cavities' },
    { id: 53, q: 'What is an important early task for an engineer in the design phase?', options: ['Building prototypes', 'Identifying major cost drivers', 'Identifying production methods', 'Choosing materials'], answer: 'Identifying major cost drivers' },
    { id: 54, q: 'What material is commonly used to make the mould in die casting?', options: ['Wax', 'Sand', 'Steel or iron', 'Plastic'], answer: 'Steel or iron' },
    { id: 55, q: 'Why should manufacturing expertise be involved early?', options: ['They may be more creative than engineers', 'To speed up the production process', 'To avoid impractical designs', 'To speed up the design process'], answer: 'To avoid impractical designs' },
    { id: 56, q: 'What is grinding mainly used for?', options: ['Rough cutting', 'Smooth and accurate surface finishing', 'Drilling holes', 'Melting materials'], answer: 'Smooth and accurate surface finishing' },
    { id: 57, q: 'What product is blow moulding commonly used for?', options: ['Steel beams', 'Ceramic tiles', 'Plastic bottles and containers', 'Engine blocks'], answer: 'Plastic bottles and containers' },
    { id: 58, q: 'How does press forging differ from drop forging?', options: ['It uses colder materials', 'It applies force gradually rather than through sudden blows', 'It requires no dies', 'It only works with aluminum'], answer: 'It applies force gradually rather than through sudden blows' },
    { id: 59, q: 'What is the “tool” in cutting processes?', options: ['The finished product', 'The material being removed', 'The object that removes material', 'The machine base'], answer: 'The object that removes material' },
    { id: 60, q: 'What distinguishes hot working from cold working?', options: ['Hot working uses plastics, cold working uses metals', 'Hot working occurs above the recrystallization temperature', 'Hot working always involves melting the material', 'Cold working only applies to sheet metal'], answer: 'Hot working occurs above the recrystallization temperature' },
    { id: 61, q: 'What is cutting speed?', options: ['Speed of coolant flow', 'Speed of tool rotation or oscillation', 'Speed of chip removal', 'Speed of material removal'], answer: 'Speed of tool rotation or oscillation' },
    { id: 62, q: 'What is the main focus of prototypes?', options: ['Manufacturability', 'All answers stated', 'Functionality', 'Marketing'], answer: 'All answers stated' },
    { id: 63, q: 'What is Design for Manufacturing (DFM)?', options: ['Designing only for aesthetics', 'Designing products to be easy and cost-effective to manufacture', 'Designing only prototypes', 'Designing without constraints'], answer: 'Designing products to be easy and cost-effective to manufacture' },
    { id: 64, q: 'Which type of forging uses two dies to shape a heated workpiece?', options: ['Open die forging', 'Closed (drop) die forging', 'Rolling', 'Wire drawing'], answer: 'Closed (drop) die forging' },
    { id: 65, q: 'Why is geometric inspection important?', options: ['To improve product appearance only', 'To verify that dimensions and tolerances are maintained', 'To reduce machine weight', 'To increase production speed'], answer: 'To verify that dimensions and tolerances are maintained' },
    { id: 66, q: 'What is a key benefit of Design for Assembly (DFA)?', options: ['Lower manufacturing cost', 'More sophisticated assembly', 'Simpler assembly processes', 'Increased assembly processes'], answer: 'Simpler assembly processes' },
    { id: 67, q: 'What is a key advantage of spinning compared to deep drawing?', options: ['It creates thicker materials', 'It maintains a more constant material thickness', 'It only requires hot working', 'It eliminates the need for a die'], answer: 'It maintains a more constant material thickness' },
    { id: 68, q: 'What is the purpose of the sprue in casting?', options: ['Cooling the mould', 'Removing excess metal', 'Allowing molten metal to flow into the mould', 'Supporting the mould structure'], answer: 'Allowing molten metal to flow into the mould' },
    { id: 69, q: 'What is the purpose of proof testing?', options: ['To check surface finish only', "To test a component's strength by loading it to its safety limit", 'To measure dimensions', 'To identify material composition'], answer: "To test a component's strength by loading it to its safety limit" },
    { id: 70, q: 'What is a material removal process?', options: ['Adding material layer by layer', 'Removing material from a workpiece', 'Changing material color', 'Heating material without shaping'], answer: 'Removing material from a workpiece' },
    { id: 71, q: 'What does “Design for X” refer to?', options: ['Designing only for cost', 'Designing only for manufacturing', 'Designing with a specific focus depending on “X”', 'Designing only prototypes'], answer: 'Designing with a specific focus depending on “X”' },
    { id: 72, q: 'What is a key advantage of ultrasonic testing?', options: ['It can inspect components using access to only one surface', 'It does not require the component to be transparent', 'It works on plastics', 'It is a non-destructive test'], answer: 'It can inspect components using access to only one surface' },
    { id: 73, q: 'Which moulding process is commonly used for thermoplastics?', options: ['Compression moulding', 'Injection moulding', 'Sand casting', 'Slip casting'], answer: 'Injection moulding' },
    { id: 74, q: 'What principle does radiographic inspection use?', options: ['Sound waves', 'X-rays', 'Magnetic fields', 'Hydraulic pressure'], answer: 'X-rays' },
    { id: 75, q: 'What are the three stages of powder forming?', options: ['Melting, rolling, polishing', 'Powder manufacturing, compaction, sintering', 'Casting, drilling, grinding', 'Mixing, extrusion, cooling'], answer: 'Powder manufacturing, compaction, sintering' },
    { id: 76, q: 'Why must GO/NO-GO gauges be checked periodically?', options: ['Product values may have changed', 'They wear and have their own tolerances', 'They become magnetic', 'Production methods have changed'], answer: 'They wear and have their own tolerances' },
    { id: 77, q: 'What does cutting depth represent?', options: ['Width of the workpiece', 'Depth the tool penetrates into the material', 'Tool diameter', 'Chip thickness'], answer: 'Depth the tool penetrates into the material' },
    { id: 78, q: 'Why is cold rolling often used as a final process?', options: ['It is cheaper than hot rolling', 'It produces better dimensional control', 'It forms the metal more evenly', 'It requires less equipment'], answer: 'It produces better dimensional control' },
    { id: 79, q: 'What is a limitation of manual measuring tools such as rulers and calipers?', options: ['They cannot measure length', 'They are unsuitable for large-scale quality control', 'They require electricity', 'They can only measure metals'], answer: 'They are unsuitable for large-scale quality control' },
    { id: 80, q: 'Deep drawing requires materials that are:', options: ['Have low yield strength', 'Hard and rigid', 'Highly ductile', 'Non-metallic'], answer: 'Highly ductile' },
    { id: 81, q: 'What is a benefit of hot working?', options: ['Better dimensional control than cold working', 'Greater deformation without fracture risk', 'Increased brittleness', 'Lower ductility'], answer: 'Greater deformation without fracture risk' },
    { id: 82, q: 'What is “turning”?', options: ['Rotating the tool', 'Rotating the workpiece while cutting', 'Drilling holes', 'Grinding surfaces'], answer: 'Rotating the workpiece while cutting' },
    { id: 83, q: 'Which factor does NOT influence chip formation?', options: ['Cutting speed', 'Tool geometry', 'Tool and workpiece material', 'Coolant use'], answer: 'Coolant use' },
    { id: 84, q: 'In a NO-GO gauge inspection, what should happen?', options: ['The component must pass through the gauge', 'The component must rotate freely', 'The component must not pass through the gauge', 'The component must be polished first'], answer: 'The component must not pass through the gauge' },
    { id: 85, q: 'What information should a good serial number provide?', options: ['The product price', 'The material used', 'Information about where and when the component was produced', 'Customer details for quality and tracking purposes'], answer: 'Information about where and when the component was produced' },
    { id: 86, q: 'Why are 3D printers often unsuitable for mass production?', options: ['They are too accurate', 'They cannot produce complex geometry', 'They do not scale well', 'They use too little material'], answer: 'They do not scale well' },
    { id: 87, q: 'What is melt atomization?', options: ['Compressing powder in a die', 'Cooling molten metal slowly', 'Breaking molten metal into fine particles using a jet', 'Grinding ceramics into powder'], answer: 'Breaking molten metal into fine particles using a jet' },
    { id: 88, q: 'What challenge is commonly encountered during sheet metal bending?', options: ['Melting of the sheet', 'Spring-back after bending', 'Localized yielding', 'Crack propagation'], answer: 'Spring-back after bending' },
    { id: 89, q: 'Why is it important to match software to processes?', options: ['To improve aesthetics', 'To avoid design issues', 'To reduce production costs', 'To simplify reports'], answer: 'To avoid design issues' },
    { id: 90, q: 'What is the main purpose of upset forging?', options: ['Reducing the diameter of a workpiece', 'Increasing the diameter by compressing its length', 'Producing sheet metal', 'Creating holes in metal'], answer: 'Increasing the diameter by compressing its length' },
    { id: 91, q: 'What does a CMM use to measure a component?', options: ['A laser beam only', 'A hydraulic press', 'A probe mounted on a 3-axis frame', 'A magnetic field'], answer: 'A probe mounted on a 3-axis frame' },
    { id: 92, q: 'What can happen if tolerances are too tight?', options: ['Faster production', 'Need for specialized tools', 'Reduced cost', 'Easier assembly'], answer: 'Need for specialized tools' },
    { id: 93, q: 'Which is a good design practice?', options: ['Adding complex features', 'Keeping sharp internal corners', 'Simplifying features', 'Increasing protrusions'], answer: 'Simplifying features' },
    { id: 94, q: 'What is the main function of a lathe?', options: ['Apply surface finishes', 'Rotate the workpiece and remove material', 'Melt the material', 'Apply coatings to cylindrical components'], answer: 'Rotate the workpiece and remove material' },
    { id: 95, q: 'What is the difference between up milling and down milling?', options: ['Tool material', 'Direction of tool rotation relative to motion', 'Cutting depth', 'Feed rate'], answer: 'Direction of tool rotation relative to motion' },
    { id: 96, q: 'What is G-code used for?', options: ['Cooling the machine', 'Programming CNC machine movements', 'Measuring tolerances', 'Controlling chip size'], answer: 'Programming CNC machine movements' },
    { id: 97, q: 'What can radiographic testing reveal?', options: ['Surface color variations only', 'Cracks and internal air pockets', 'Material hardness', 'Surface roughness'], answer: 'Cracks and internal air pockets' },
    { id: 98, q: 'If material cost dominates (50–60%), what should the design focus on?', options: ['Decreasing assembly complexity', 'Minimizing material usage efficiently', 'Additive manufacturing processes over material removal', 'Decreasing tolerances everywhere'], answer: 'Minimizing material usage efficiently' },
    { id: 99, q: 'Why can’t machining tools create perfect internal 90° corners?', options: ['Lack of precision', 'Tool shape limitations', 'Software issues', 'Material weakness/stress concentrations'], answer: 'Tool shape limitations' },
    { id: 100, q: 'Which of the following is one aim of quality control?', options: ['Increasing product reliability', 'Eliminating all defects', 'Replacing manufacturing processes', 'Reducing material strength'], answer: 'Increasing product reliability' }
  ];

  let quiz = [];
  let currentIndex = 0;
  let selected = '';
  let answered = false;
  let currentScore = 0;
  let quizStarted = false;
  let quizFinished = false;
  let currentMode = '';

  let progress = {
    points: 0,
    totalAnswered: 0,
    totalCorrect: 0,
    best30: 0,
    best100: 0,
    sessions: [],
    questionStats: {},
    wrongLog: []
  };

  $: current = quiz[currentIndex];
  $: accuracy = progress.totalAnswered > 0
    ? Math.round((progress.totalCorrect / progress.totalAnswered) * 100)
    : 0;
  $: wrongIds = Object.entries(progress.questionStats)
    .filter(([, stat]) => stat.lastWrong)
    .map(([id]) => Number(id));
  $: weakCount = wrongIds.length;

  onMount(() => {
    loadProgress();
  });

  const loadProgress = () => {
    if (!browser) return;

    const saved = localStorage.getItem(STORAGE_KEY);
    if (!saved) return;

    try {
      progress = JSON.parse(saved);
    } catch (error) {
      console.error('Could not load progress:', error);
    }
  };

  const saveProgress = () => {
    if (!browser) return;
    localStorage.setItem(STORAGE_KEY, JSON.stringify(progress));
  };

  const shuffle = (array) => {
    const copy = [...array];

    for (let i = copy.length - 1; i > 0; i -= 1) {
      const j = Math.floor(Math.random() * (i + 1));
      [copy[i], copy[j]] = [copy[j], copy[i]];
    }

    return copy;
  };

  const makeQuizQuestion = (question) => {
    const shuffledOptions = shuffle(question.options);

    return {
      ...question,
      shuffledOptions
    };
  };

  const startQuiz = (mode) => {
    let pool = [];

    if (mode === 'wrong') {
      pool = questions.filter((question) => wrongIds.includes(question.id));

      if (pool.length === 0) {
        alert('No saved wrong questions yet. Do a 30 or 100 question quiz first.');
        return;
      }
    } else {
      pool = questions;
    }

    const count = mode === '30' ? 30 : mode === '100' ? 100 : pool.length;

    quiz = shuffle(pool).slice(0, count).map(makeQuizQuestion);
    currentIndex = 0;
    selected = '';
    answered = false;
    currentScore = 0;
    quizStarted = true;
    quizFinished = false;
    currentMode = mode;
  };

  const submitAnswer = () => {
    if (!selected || answered || !current) return;

    const isCorrect = selected === current.answer;
    const oldStats = progress.questionStats[current.id] || {
      attempts: 0,
      correct: 0,
      wrong: 0,
      lastWrong: false
    };

    const newStats = {
      ...oldStats,
      attempts: oldStats.attempts + 1,
      correct: oldStats.correct + (isCorrect ? 1 : 0),
      wrong: oldStats.wrong + (isCorrect ? 0 : 1),
      lastWrong: !isCorrect
    };

    progress = {
      ...progress,
      points: progress.points + (isCorrect ? 1 : 0),
      totalAnswered: progress.totalAnswered + 1,
      totalCorrect: progress.totalCorrect + (isCorrect ? 1 : 0),
      questionStats: {
        ...progress.questionStats,
        [current.id]: newStats
      }
    };

    if (isCorrect) {
      currentScore += 1;
    } else {
      progress = {
        ...progress,
        wrongLog: [
          {
            id: current.id,
            question: current.q,
            selected,
            correct: current.answer,
            date: new Date().toLocaleString()
          },
          ...progress.wrongLog
        ].slice(0, 200)
      };
    }

    answered = true;
    saveProgress();
  };

  const nextQuestion = () => {
    if (currentIndex + 1 >= quiz.length) {
      finishQuiz();
      return;
    }

    currentIndex += 1;
    selected = '';
    answered = false;
  };

  const finishQuiz = () => {
    const percent = Math.round((currentScore / quiz.length) * 100);
    const session = {
      mode: currentMode,
      score: currentScore,
      total: quiz.length,
      percent,
      date: new Date().toLocaleString()
    };

    progress = {
      ...progress,
      best30: currentMode === '30' ? Math.max(progress.best30, percent) : progress.best30,
      best100: currentMode === '100' ? Math.max(progress.best100, percent) : progress.best100,
      sessions: [session, ...progress.sessions].slice(0, 20)
    };

    quizFinished = true;
    quizStarted = false;
    saveProgress();
  };

  const clearWrongQuestion = (id) => {
    const oldStats = progress.questionStats[id];
    if (!oldStats) return;

    progress = {
      ...progress,
      questionStats: {
        ...progress.questionStats,
        [id]: {
          ...oldStats,
          lastWrong: false
        }
      }
    };

    saveProgress();
  };

  const resetProgress = () => {
    const confirmed = confirm('Are you sure? This deletes all saved progress and wrong answers.');
    if (!confirmed) return;

    progress = {
      points: 0,
      totalAnswered: 0,
      totalCorrect: 0,
      best30: 0,
      best100: 0,
      sessions: [],
      questionStats: {},
      wrongLog: []
    };

    quiz = [];
    currentIndex = 0;
    selected = '';
    answered = false;
    currentScore = 0;
    quizStarted = false;
    quizFinished = false;
    currentMode = '';

    saveProgress();
  };
</script>

<svelte:head>
  <title>Mek eksamen practice</title>
</svelte:head>

<main class="page">
  <section class="hero">
    <div>
      <p class="eyebrow">Mek eksamen practice</p>
      <h1>Eksam practice</h1>
    </div>

    <div class="stats-grid">
      <div class="stat-card">
        <span>Total points</span>
        <strong>{progress.points}</strong>
      </div>
      <div class="stat-card">
        <span>Accuracy</span>
        <strong>{accuracy}%</strong>
      </div>
      <div class="stat-card">
        <span>Wrong questions</span>
        <strong>{weakCount}</strong>
      </div>
      <div class="stat-card">
        <span>Best 30Q</span>
        <strong>{progress.best30}%</strong>
      </div>
    </div>
  </section>

  <section class="controls card">
    <button on:click={() => startQuiz('30')}>Start 30 random questions</button>
    <button on:click={() => startQuiz('100')}>Start all 100 randomized</button>
    <button on:click={() => startQuiz('wrong')} class="warning">Practise only wrong answers</button>
    <button on:click={resetProgress} class="danger">Reset progress</button>
  </section>

  {#if quizStarted && current}
    <section class="quiz card">
      <div class="quiz-top">
        <p>Question {currentIndex + 1} / {quiz.length}</p>
        <p>Current score: {currentScore} / {quiz.length}</p>
      </div>

      <h2>{current.q}</h2>
      <p class="question-id">Original question #{current.id}</p>

      <div class="options">
        {#each current.shuffledOptions as option, index}
          <label
            class:chosen={selected === option}
            class:correct={answered && option === current.answer}
            class:wrong={answered && selected === option && option !== current.answer}
          >
            <input
              type="radio"
              name="answer"
              bind:group={selected}
              value={option}
              disabled={answered}
            />
            <span>{String.fromCharCode(65 + index)}.</span>
            {option}
          </label>
        {/each}
      </div>

      {#if !answered}
        <button on:click={submitAnswer} disabled={!selected}>Submit answer</button>
      {:else}
        <div class:feedback-correct={selected === current.answer} class:feedback-wrong={selected !== current.answer} class="feedback">
          {#if selected === current.answer}
            Correct ✅
          {:else}
            Wrong ❌ Correct answer: <strong>{current.answer}</strong>
          {/if}
        </div>

        <button on:click={nextQuestion}>
          {currentIndex + 1 >= quiz.length ? 'Finish quiz' : 'Next question'}
        </button>
      {/if}
    </section>
  {/if}

  {#if quizFinished}
    <section class="card result">
      <h2>Quiz finished</h2>
      <p>You got <strong>{currentScore}</strong> out of <strong>{quiz.length}</strong>.</p>
      <p>Score: <strong>{Math.round((currentScore / quiz.length) * 100)}%</strong></p>
    </section>
  {/if}

  <section class="card">
    <h2>Progress history</h2>

    {#if progress.sessions.length === 0}
      <p class="muted">No completed quizzes yet.</p>
    {:else}
      <div class="history">
        {#each progress.sessions as session}
          <div class="history-row">
            <span>{session.date}</span>
            <strong>{session.mode.toUpperCase()} mode</strong>
            <span>{session.score}/{session.total} = {session.percent}%</span>
          </div>
        {/each}
      </div>
    {/if}
  </section>

  <section class="card">
    <h2>Saved wrong answers</h2>

    {#if progress.wrongLog.length === 0}
      <p class="muted">No wrong answers saved yet.</p>
    {:else}
      <div class="wrong-list">
        {#each progress.wrongLog as item}
          <article class="wrong-card">
            <div>
              <p class="question-id">Question #{item.id} · {item.date}</p>
              <h3>{item.question}</h3>
              <p><strong>Your answer:</strong> {item.selected}</p>
              <p><strong>Correct answer:</strong> {item.correct}</p>
            </div>
            <button class="small" on:click={() => clearWrongQuestion(item.id)}>Mark as learned</button>
          </article>
        {/each}
      </div>
    {/if}
  </section>
</main>

<style>
  :global(body) {
    margin: 0;
    font-family: Arial, Helvetica, sans-serif;
    background: #101827;
    color: #f8fafc;
  }

  .page {
    max-width: 1050px;
    margin: 0 auto;
    padding: 32px 18px 60px;
  }

  .hero {
    display: grid;
    grid-template-columns: 1.1fr 1fr;
    gap: 20px;
    align-items: center;
    margin-bottom: 20px;
  }

  .eyebrow {
    color: #93c5fd;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.08em;
    margin: 0 0 8px;
  }

  h1 {
    font-size: clamp(2rem, 5vw, 4rem);
    line-height: 1;
    margin: 0;
  }

  h2 {
    margin-top: 0;
  }

  .subtitle,
  .muted {
    color: #cbd5e1;
  }

  .stats-grid {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 12px;
  }

  .stat-card,
  .card {
    background: rgba(255, 255, 255, 0.08);
    border: 1px solid rgba(255, 255, 255, 0.14);
    border-radius: 18px;
    box-shadow: 0 18px 45px rgba(0, 0, 0, 0.25);
  }

  .stat-card {
    padding: 18px;
  }

  .stat-card span {
    display: block;
    color: #cbd5e1;
    margin-bottom: 8px;
  }

  .stat-card strong {
    font-size: 2rem;
  }

  .card {
    padding: 22px;
    margin-top: 18px;
  }

  .controls {
    display: flex;
    flex-wrap: wrap;
    gap: 12px;
  }

  button {
    border: 0;
    border-radius: 12px;
    padding: 12px 16px;
    background: #2563eb;
    color: white;
    font-weight: 700;
    cursor: pointer;
  }

  button:hover {
    filter: brightness(1.08);
  }

  button:disabled {
    cursor: not-allowed;
    opacity: 0.5;
  }

  .warning {
    background: #d97706;
  }

  .danger {
    background: #dc2626;
  }

  .small {
    padding: 9px 12px;
    font-size: 0.9rem;
    background: #475569;
    align-self: flex-start;
  }

  .quiz-top,
  .history-row {
    display: flex;
    justify-content: space-between;
    gap: 12px;
    color: #cbd5e1;
  }

  .question-id {
    color: #93c5fd;
    font-size: 0.92rem;
  }

  .options {
    display: grid;
    gap: 10px;
    margin: 22px 0;
  }

  label {
    display: flex;
    align-items: center;
    gap: 10px;
    padding: 14px;
    border-radius: 14px;
    background: rgba(255, 255, 255, 0.07);
    border: 1px solid rgba(255, 255, 255, 0.14);
    cursor: pointer;
  }

  label span {
    font-weight: 800;
    color: #bfdbfe;
  }

  label.chosen {
    border-color: #60a5fa;
    background: rgba(37, 99, 235, 0.25);
  }

  label.correct {
    border-color: #22c55e;
    background: rgba(34, 197, 94, 0.22);
  }

  label.wrong {
    border-color: #ef4444;
    background: rgba(239, 68, 68, 0.2);
  }

  input {
    accent-color: #2563eb;
  }

  .feedback {
    padding: 14px;
    border-radius: 14px;
    margin-bottom: 14px;
  }

  .feedback-correct {
    background: rgba(34, 197, 94, 0.18);
    border: 1px solid rgba(34, 197, 94, 0.45);
  }

  .feedback-wrong {
    background: rgba(239, 68, 68, 0.18);
    border: 1px solid rgba(239, 68, 68, 0.45);
  }

  .result {
    border-color: rgba(34, 197, 94, 0.45);
  }

  .history,
  .wrong-list {
    display: grid;
    gap: 12px;
  }

  .history-row,
  .wrong-card {
    padding: 14px;
    border-radius: 14px;
    background: rgba(255, 255, 255, 0.06);
  }

  .wrong-card {
    display: flex;
    justify-content: space-between;
    gap: 18px;
  }

  .wrong-card h3 {
    margin: 4px 0 10px;
  }

  @media (max-width: 760px) {
    .hero {
      grid-template-columns: 1fr;
    }

    .stats-grid {
      grid-template-columns: 1fr 1fr;
    }

    .quiz-top,
    .history-row,
    .wrong-card {
      flex-direction: column;
    }
  }
</style>
