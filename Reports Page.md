// --- SIMULASI IMPOR UNTUK MENGHINDARI RESOLUSI PATH ERROR ---

// SIMULASI: Layout Component
const Layout = ({ children }: { children: React.ReactNode }) => (
    <div className="min-h-screen bg-gray-50 lg:pl-64 p-8">
        <header className="mb-8 p-4 bg-white shadow rounded-xl">
            <h1 className="text-xl font-bold text-indigo-700">AMAK - Mock Layout (Laporan)</h1>
        </header>
        {children}
    </div>
);

// SIMULASI: Utility Function (formatDate)
const formatDate = (date: Date | string): string => {
    if (!date) return 'N/A';
    try {
        const d = date instanceof Date ? date : new Date(date);
        return d.toLocaleDateString('id-ID', { year: 'numeric', month: '2-digit', day: '2-digit' });
    } catch {
        return 'Invalid Date';
    }
};

// --- MOCK RBAC & PRISMA SETUP ---
type Role = 'Admin' | 'PK';
const MOCK_USER_ROLE: Role = 'Admin'; 
const MOCK_CELL_GROUP_ID = 'group-1'; 
// ---------------------------------

// Asumsi Model Type
type ReportRow = {
    personId: string;
    fullName: string;
    cellGroupName: string;
    attendance: { date: Date, isPresent: boolean }[];
    totalMeetings: number;
    totalPresent: number;
    attendanceRate: string;
};

// Data Mock Laporan
const mockReportData: ReportRow[] = [
    {
        personId: 'person-1',
        fullName: 'Jane Smith (PK A)',
        cellGroupName: 'Komsel Pemuda A',
        attendance: [
            { date: new Date('2024-10-01'), isPresent: true },
            { date: new Date('2024-10-08'), isPresent: false },
            { date: new Date('2024-10-15'), isPresent: true },
            { date: new Date('2024-10-22'), isPresent: true },
        ],
        totalPresent: 3,
        totalMeetings: 4,
        attendanceRate: '75%',
    },
    {
        personId: 'person-2',
        fullName: 'Budi Member A',
        cellGroupName: 'Komsel Pemuda A',
        attendance: [
            { date: new Date('2024-10-01'), isPresent: true },
            { date: new Date('2024-10-08'), isPresent: true },
            { date: new Date('2024-10-15'), isPresent: true },
            { date: new Date('2024-10-22'), isPresent: true },
        ],
        totalPresent: 4,
        totalMeetings: 4,
        attendanceRate: '100%',
    },
    {
        personId: 'person-3',
        fullName: 'Citra Member B',
        cellGroupName: 'Komsel Dewasa B',
        attendance: [
            { date: new Date('2024-10-01'), isPresent: false },
            { date: new Date('2024-10-08'), isPresent: true },
            { date: new Date('2024-10-15'), isPresent: false },
            { date: new Date('2024-10-22'), isPresent: false },
        ],
        totalPresent: 1,
        totalMeetings: 4,
        attendanceRate: '25%',
    },
];

// Simulasi Server Side Fetch Laporan
async function fetchReports(filters: { startDate?: string, endDate?: string, cellGroupId?: string }) {
    // Implementasi filter untuk PK: PK hanya melihat Komselnya sendiri.
    const filteredData = mockReportData.filter(row => {
        const groupMatch = MOCK_USER_ROLE === 'Admin' 
            ? (!filters.cellGroupId || row.cellGroupName.includes(filters.cellGroupId)) 
            : row.cellGroupName.includes('Komsel Pemuda A'); // Filter berdasarkan MOCK_CELL_GROUP_ID

        // Simulasi filter tanggal di server/data
        return groupMatch;
    });

    return filteredData;
}


export default async function ReportsPage({ searchParams }: { searchParams: { group?: string, start?: string, end?: string } }) {
    const filters = {
        cellGroupId: searchParams.group,
        startDate: searchParams.start,
        endDate: searchParams.end,
    };
    
    const reports = await fetchReports(filters);

    // Kumpulkan semua tanggal pertemuan unik
    const allDates: Date[] = reports.reduce((dates, row) => {
        row.attendance.forEach(att => {
            // Mengubah ke string agar perbandingan tanggal lebih akurat
            const attDateString = att.date.toISOString().split('T')[0];
            if (!dates.find(d => d.toISOString().split('T')[0] === attDateString)) {
                dates.push(att.date);
            }
        });
        return dates;
    }, [] as Date[]).sort((a, b) => a.getTime() - b.getTime()); // Urutkan tanggal

    return (
        <Layout>
            <div className="max-w-7xl mx-auto space-y-8">
                <h1 className="text-3xl font-bold text-gray-900">Modul Laporan Kehadiran</h1>

                {/* Filter Section (L-1) */}
                <div className="bg-white p-6 rounded-xl shadow-md">
                    <h2 className="text-xl font-semibold mb-4 text-gray-700">Filter Laporan</h2>
                    {/* Menggunakan elemen a biasa untuk simulasi navigasi dengan searchParams */}
                    <form className="grid grid-cols-1 md:grid-cols-4 gap-4">
                        <input type="date" name="start" defaultValue={filters.startDate} className="p-3 border rounded-lg" />
                        <input type="date" name="end" defaultValue={filters.endDate} className="p-3 border rounded-lg" />
                        <select name="group" defaultValue={filters.cellGroupId} disabled={MOCK_USER_ROLE === 'PK'} className="p-3 border rounded-lg bg-white">
                            <option value="">{MOCK_USER_ROLE === 'PK' ? 'Komsel Anda' : 'Semua Komsel'}</option>
                            {MOCK_USER_ROLE === 'Admin' && (
                                <>
                                    <option value="Komsel Pemuda A">Komsel Pemuda A</option>
                                    <option value="Komsel Dewasa B">Komsel Dewasa B</option>
                                </>
                            )}
                        </select>
                        <button type="submit" className="p-3 bg-indigo-600 text-white font-medium rounded-lg hover:bg-indigo-700 transition">Terapkan Filter</button>
                    </form>
                </div>

                {/* Tabel Laporan Agregat (L-3) */}
                <div className="bg-white p-6 rounded-xl shadow-md">
                    <h2 className="text-xl font-semibold mb-4 text-gray-700">Ringkasan Kehadiran Anggota</h2>
                    
                    <div className="overflow-x-auto">
                        <table className="min-w-full divide-y divide-gray-200">
                            <thead className="bg-gray-50">
                                <tr>
                                    <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider sticky left-0 bg-gray-50">Nama Anggota</th>
                                    <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Komsel</th>
                                    <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Total Hadir</th>
                                    <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Total Pertemuan</th>
                                    <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Rata-rata (%)</th>
                                    {allDates.map((date, index) => (
                                        <th key={index} className="px-3 py-3 text-center text-xs font-medium text-gray-500 uppercase tracking-wider min-w-[100px] border-l border-gray-200">
                                            {formatDate(date)}
                                        </th>
                                    ))}
                                </tr>
                            </thead>
                            <tbody className="bg-white divide-y divide-gray-200">
                                {reports.map((row) => (
                                    <tr key={row.personId} className="hover:bg-gray-50">
                                        <td className="px-6 py-4 whitespace-nowrap text-sm font-medium text-gray-900 sticky left-0 bg-white hover:bg-gray-50">{row.fullName}</td>
                                        <td className="px-6 py-4 whitespace-nowrap text-sm text-gray-500">{row.cellGroupName}</td>
                                        <td className="px-6 py-4 whitespace-nowrap text-sm text-gray-900 font-semibold">{row.totalPresent}</td>
                                        <td className="px-6 py-4 whitespace-nowrap text-sm text-gray-500">{row.totalMeetings}</td>
                                        <td className="px-6 py-4 whitespace-nowrap text-sm text-gray-900 font-bold">{row.attendanceRate}</td>
                                        {allDates.map((date, index) => {
                                            const att = row.attendance.find(a => a.date.getTime() === date.getTime());
                                            const status = att ? (att.isPresent ? 'H' : 'T') : '-';
                                            const color = att ? (att.isPresent ? 'text-green-600' : 'text-red-600') : 'text-gray-400';
                                            return (
                                                <td key={index} className={`px-3 py-4 whitespace-nowrap text-center text-sm font-bold border-l border-gray-100 ${color}`}>
                                                    {status}
                                                </td>
                                            );
                                        })}
                                    </tr>
                                ))}
                            </tbody>
                        </table>
                    </div>
                    
                    {reports.length === 0 && (
                        <p className="text-center py-10 text-gray-500">
                            Tidak ada data laporan yang sesuai dengan filter.
                        </p>
                    )}
                </div>
            </div>
        </Layout>
    );
}
