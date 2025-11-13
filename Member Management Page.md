// Hapus import yang bermasalah dan ganti dengan simulasi/mock di bawah
// import Layout from '@/components/ui/Layout';
// import { fetchMembers, manageMemberAction } from './actions';
// import MemberForm from './components/MemberForm';
// import { formatDate, truncateString } from '@/lib/utils';
// import { useState } from 'react';

// --- SIMULASI IMPOR DAN ALIAS UNTUK MENGHINDARI RESOLUSI PATH ERROR ---

// SIMULASI: Layout Component
const Layout = ({ children }: { children: React.ReactNode }) => (
    <div className="min-h-screen bg-gray-50 lg:pl-64 p-8">
        <header className="mb-8 p-4 bg-white shadow rounded-lg">
            <h1 className="text-xl font-bold text-indigo-700">AMAK - Mock Layout</h1>
        </header>
        {children}
    </div>
);

// SIMULASI: Utility Functions
const formatDate = (date: Date): string => {
    // Implementasi mock formatDate
    if (!date) return 'N/A';
    try {
        const d = date instanceof Date ? date : new Date(date);
        return d.toLocaleDateString('id-ID', { year: 'numeric', month: '2-digit', day: '2-digit' });
    } catch {
        return 'Invalid Date';
    }
};

const truncateString = (str: string | null | undefined, maxLength: number = 20): string => {
    if (!str) return 'N/A';
    return str.length > maxLength ? str.substring(0, maxLength) + '...' : str;
};

// SIMULASI: Server Actions
type ActionResponse = { success?: string, error?: string };
const fetchMembers = async () => {
    // Mock data untuk simulasi
    const mockMembers: MemberData[] = [
        { id: 'p1', fullName: 'Budi Santoso', birthDate: new Date('1995-05-15'), memberId: 'm1', cellGroupId: 'g1', cellGroupName: 'Komsel Dewasa A', isRemoved: false },
        { id: 'p2', fullName: 'Citra Dewi', birthDate: new Date('2000-11-20'), memberId: 'm2', cellGroupId: 'g1', cellGroupName: 'Komsel Dewasa A', isRemoved: true },
        { id: 'p3', fullName: 'Dino Mahesa', birthDate: new Date('2003-01-01'), memberId: 'm3', cellGroupId: 'g2', cellGroupName: 'Komsel Remaja X', isRemoved: false },
    ];
    const mockGroups = [{ id: 'g1', name: 'Komsel Dewasa A' }, { id: 'g2', name: 'Komsel Remaja X' }];
    
    return { membersData: mockMembers, groupOptions: mockGroups };
};

const manageMemberAction = async (formData: FormData): Promise<ActionResponse> => ({ success: 'Simulasi aksi anggota berhasil.' });

// SIMULASI: MemberForm Component (Hanya Placeholder)
const MemberForm = ({ action, groupOptions, canEditGroup }: { action: (formData: FormData) => Promise<ActionResponse>, groupOptions: any[], canEditGroup: boolean }) => (
    <div className="p-4 bg-blue-50 border border-blue-200 rounded-lg text-blue-700">
        <p className="font-semibold">Placeholder: MemberForm</p>
        <p className="text-sm">Formulir CRUD Anggota akan ditampilkan di sini.</p>
    </div>
);

// -----------------------------------------------------------------------------

// --- MOCK RBAC SETUP ---
type Role = 'Admin' | 'PK';
const MOCK_USER_ROLE: Role = 'Admin'; 
// -----------------------

// Asumsi Model Type
type MemberData = { 
    id: string, 
    fullName: string, 
    birthDate: Date, 
    memberId: string, 
    cellGroupId: string, 
    cellGroupName: string, 
    isRemoved: boolean 
};

// Komponen Pembantu untuk Tombol Edit (Simulasi Client Component)
const MemberEditButton = ({ member, groupOptions, action, canEditGroup }: { 
    member: MemberData, 
    groupOptions: any[], 
    action: (formData: FormData) => Promise<any>,
    canEditGroup: boolean
}) => {
    // Mengganti penggunaan state/client hooks yang tidak perlu di komponen server.
    return (
        <button
            onClick={() => alert(`Simulasi Edit Anggota: ${member.fullName}`)}
            className="text-indigo-600 hover:text-indigo-900 text-sm font-medium transition-colors"
        >
            Edit
        </button>
    );
};


export default async function MembersPage() {
  const { membersData, groupOptions } = await fetchMembers();

  const isAdmin = MOCK_USER_ROLE === 'Admin';
  const canEditGroup = isAdmin; // Hanya Admin yang bisa ganti Komsel anggota

  return (
    <Layout>
      <div className="max-w-7xl mx-auto space-y-8">
        <h1 className="text-3xl font-bold text-gray-900">
          Manajemen Anggota Komsel
        </h1>

        {/* Form Tambah Anggota */}
        <div className="bg-white p-6 rounded-xl shadow-md">
            <h2 className="text-xl font-semibold mb-4 text-gray-700">Tambah Anggota Baru</h2>
            <MemberForm 
                action={manageMemberAction} 
                groupOptions={groupOptions} 
                canEditGroup={canEditGroup}
            />
        </div>

        {/* Daftar Anggota */}
        <div className="bg-white p-6 rounded-xl shadow-md">
          <h2 className="text-xl font-semibold mb-4 text-gray-700">Daftar Anggota ({membersData.length})</h2>
          
          <div className="overflow-x-auto">
            <table className="min-w-full divide-y divide-gray-200">
              <thead className="bg-gray-50">
                <tr>
                  <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Nama Lengkap</th>
                  <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Tanggal Lahir</th>
                  <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Kelompok Sel</th>
                  <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Status</th>
                  <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Aksi</th>
                </tr>
              </thead>
              <tbody className="bg-white divide-y divide-gray-200">
                {membersData.map((member) => (
                  <tr key={member.id} className="hover:bg-gray-50">
                    <td className="px-6 py-4 whitespace-nowrap text-sm font-medium text-gray-900">
                      {member.fullName}
                    </td>
                    <td className="px-6 py-4 whitespace-nowrap text-sm text-gray-500">
                      {formatDate(member.birthDate)}
                    </td>
                    <td className="px-6 py-4 whitespace-nowrap text-sm text-gray-500">
                      {member.cellGroupName}
                    </td>
                    <td className="px-6 py-4 whitespace-nowrap text-sm">
                      <span className={`px-2 inline-flex text-xs leading-5 font-semibold rounded-full ${member.isRemoved ? 'bg-red-100 text-red-800' : 'bg-green-100 text-green-800'}`}>
                        {member.isRemoved ? 'Dihapus/Pindah' : 'Aktif'}
                      </span>
                    </td>
                    <td className="px-6 py-4 whitespace-nowrap text-sm font-medium">
                      <MemberEditButton 
                        member={member} 
                        groupOptions={groupOptions} 
                        action={manageMemberAction} 
                        canEditGroup={canEditGroup}
                      />
                    </td>
                  </tr>
                ))}
              </tbody>
            </table>
          </div>
          
          {membersData.length === 0 && (
            <p className="text-center py-10 text-gray-500">
              Belum ada Anggota yang terdaftar atau Anda tidak memiliki akses ke anggota manapun.
            </p>
          )}
        </div>
      </div>
    </Layout>
  );
}
